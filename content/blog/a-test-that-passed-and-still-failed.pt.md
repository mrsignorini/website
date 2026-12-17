---
title: "Uma execução de testes que passou em tudo e mesmo assim falhou"
date: 2026-12-17
description: "Todos os testes passaram e o CI ficou vermelho: um timer de foco de uma biblioteca de diálogos rodou depois que o navegador simulado já não existia."
draft: true
---

Os 2.423 testes passaram, e o job de CI falhou mesmo assim. A única pista era uma linha impressa depois do resumo: um erro não tratado vindo de uma biblioteca de diálogos, num arquivo em que todos os testes tinham ficado verdes.

## O problema

A suíte era a do renderer de um app desktop: componentes React testados com Vitest dentro do jsdom, um navegador simulado dentro do Node. No runner compartilhado do CI o job terminou assim:

```text
Test Files  165 passed (165)
     Tests  2423 passed (2423)
    Errors  1 error

Uncaught Exception
TypeError: Failed to execute 'dispatchEvent' on 'EventTarget':
  parameter 1 is not of type 'Event'.
 > HTMLDivElement.dispatchEvent  jsdom/lib/generated/idl/EventTarget.js
 > Timeout._onTimeout            @radix-ui/react-focus-scope/dist/index.mjs

This error originated in "SessionDialogs.test.tsx" test file.
```

O Vitest está certo em falhar a execução. Um erro que ninguém captura pode esconder um bug de verdade, então conta como falha mesmo com todas as verificações passando.

No notebook, a mesma suíte passou. Rodei esse arquivo de teste 20 vezes seguidas, preso a um único núcleo de CPU: 20 aprovações. Uma falha que só aparece numa máquina ocupada é fácil de descartar como "CI instável" e mandar rodar de novo. Rodar de novo teria deixado o pipeline verde, mas não teria explicado nada.

## O que são o Radix e o seu focus scope

O [Radix UI](https://www.radix-ui.com/primitives) é uma biblioteca de componentes React sem estilo: diálogos, menus, dicas, popovers. Boa parte do valor dele está em comportamentos chatos de acertar, e muitos deles são sobre o foco do teclado.

Um bom diálogo modal segue o [padrão de diálogo WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/):

- Quando abre, o foco vai para dentro dele, para que Tab e Enter atuem no diálogo e não na página atrás.
- Quando fecha, o foco volta para onde estava, normalmente o botão que o abriu, para que quem usa teclado ou leitor de tela não se perca.

O Radix faz isso num componente chamado `FocusScope`. O detalhe que importa aqui é como ele devolve o foco ao fechar. Ele não faz isso na hora; ele agenda:

```js
// @radix-ui/react-focus-scope, ao desmontar (simplificado)
return () => {
  setTimeout(() => {
    const unmountEvent = new CustomEvent("focusScope.autoFocusOnUnmount", ...);
    container.dispatchEvent(unmountEvent);
    // ...depois devolve o foco ao elemento que o tinha
  }, 0);
};
```

`setTimeout(..., 0)` quer dizer "depois que o trabalho atual terminar". Num navegador é uma escolha sensata: o React termina de remover o diálogo e só então o foco se move. Numa execução de testes, quer dizer que ainda há uma função esperando para rodar depois que o componente já sumiu.

### Contexto do sistema

```mermaid
C4Context
  title Contexto — um teste de componente no jsdom

  Person(dev, "Desenvolvedor", "Envia uma mudança")
  System_Ext(ci, "Runner de CI", "Compartilhado, muitas vezes ocupado")
  System(vitest, "Vitest", "Roda cada arquivo de teste no seu próprio ambiente")
  System_Ext(jsdom, "jsdom", "Um navegador simulado dentro do Node")
  System_Ext(radix, "Radix FocusScope", "Move o foco para dentro e para fora dos diálogos")

  Rel(dev, ci, "Dispara o pipeline")
  Rel(ci, vitest, "Roda o job de testes")
  Rel(vitest, jsdom, "Monta e depois desmonta, por arquivo")
  Rel(radix, jsdom, "Dispara eventos de foco nos seus elementos")
```

## Como um arquivo que passa lança um erro

Depois de cada teste, o `cleanup()` do Testing Library desmonta o que o teste renderizou. Para um diálogo, isso faz o Radix agendar o seu timer de foco. Quando esse é o último teste do arquivo, o Vitest em seguida desmonta o ambiente jsdom daquele arquivo. O timer e a desmontagem disputam uma corrida:

```mermaid
sequenceDiagram
  participant T as Arquivo de teste
  participant R as Radix FocusScope
  participant N as Fila de timers do Node
  participant J as Ambiente jsdom

  Note over T: 1. O último teste abre um diálogo e passa
  T->>R: 2. afterEach: cleanup() desmonta o diálogo
  R->>N: 3. setTimeout(devolverFoco, 0)
  Note over T,J: 4. Arquivo terminado: o Vitest desmonta o jsdom
  T->>J: 5. A desmontagem devolve os globais do próprio Node
  N->>R: 6. O timer dispara (atrasado, num runner ocupado)
  R->>J: 7. dispatchEvent(new CustomEvent(...))
  Note over R,J: 8. O CustomEvent é do Node, não do jsdom: TypeError
```

O passo 8 é o erro do CI. Na desmontagem, o ambiente devolve os globais do próprio Node, e o Node tem o seu próprio `CustomEvent`. Quando o timer finalmente roda, `new CustomEvent(...)` cria a versão do Node, e o `dispatchEvent` do jsdom a recusa, porque só aceita eventos da sua própria janela: "parameter 1 is not of type 'Event'".

Numa máquina rápida, o passo 6 acontece antes do passo 4. O timer roda enquanto o jsdom ainda existe, nada quebra, e ninguém fica sabendo que o timer existia. Num runner lento e compartilhado, às vezes a desmontagem ganha.

## Provar uma corrida que não se reproduz

Uma corrida que nunca falha na sua máquina não pode ser corrigida olhando ela falhar. Então parei de tentar fazê-la falhar e medi a condição que torna a falha possível: quantos desses timers de foco ainda estão pendentes quando o arquivo termina?

Numa cópia descartável das dependências (nunca no repositório), pus um contador no timer do Radix:

```js
// patch descartável, só na cópia temporária
globalThis.__radixPending = (globalThis.__radixPending || 0) + 1;
setTimeout(() => {
  globalThis.__radixPending--;
  const unmountEvent = new CustomEvent(/* ... */);
  // ...resto sem mudança
}, 0);
```

Depois escrevi uma sonda: um arquivo de teste que abre um diálogo e, no `afterAll` (que roda depois do `afterEach` compartilhado e logo antes de o ambiente sumir), grava o contador:

```tsx
import { afterAll, it } from "vitest";
import { render, screen } from "@testing-library/react";
import { CancelDialog } from "./CancelDialog";

it("abre um diálogo", async () => {
  render(<CancelDialog open onConfirm={() => {}} onCancel={() => {}} />);
  await screen.findByTestId("cancel-dialog");
});

afterAll(() => {
  // gravado em arquivo: o console do runner pode perder saída tardia
  require("fs").appendFileSync(
    "probe-out.txt",
    `PENDING_AT_TEARDOWN=${globalThis.__radixPending ?? 0}\n`,
  );
});
```

Com o setup original, o resultado foi:

```text
PENDING_AT_TEARDOWN=1
```

Em toda execução, em qualquer máquina. Esse é o bug de verdade: a suíte sempre deixa um timer para trás depois do último teste. Se ele vai quebrar ou não, depende só de quem ganha a corrida. O notebook sempre ganhava; o runner do CI às vezes perdia.

## A correção: deixar o timer rodar enquanto o jsdom ainda existe

O `afterEach` compartilhado do setup de testes agora espera um tique do relógio real depois do `cleanup()`:

```ts
import { afterEach, vi } from "vitest";
import { cleanup } from "@testing-library/react";

afterEach(async () => {
  cleanup();
  // O FocusScope do Radix devolve o foco num setTimeout(0) agendado ao
  // desmontar. Deixa ele rodar enquanto o jsdom ainda existe, no relógio
  // real caso algum teste tenha deixado timers falsos ligados.
  vi.useRealTimers();
  await new Promise((resolve) => setTimeout(resolve, 0));
});
```

A mesma sonda com o setup novo:

```text
PENDING_AT_TEARDOWN=0
```

Isso não é "pôr uma espera e torcer". Depende de uma garantia: no Node, [timers com o mesmo atraso rodam na ordem em que foram agendados](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick). O Radix agendou o timer dele dentro do `cleanup()`, antes do nosso, então quando a nossa promise resolve a função dele já rodou. Não sobra janela para a desmontagem entrar, por mais lenta que seja a máquina.

O `vi.useRealTimers()` está ali porque um teste pode ligar timers falsos e esquecer de desligar. Com timers falsos a espera nunca terminaria, e todos os testes seguintes travariam.

A web app usava a mesma biblioteca de diálogos com o mesmo formato de setup, então a correção foi para as duas suítes, não só para a que falhou.

## O que faz uma boa limpeza de testes

1. **Trate um erro não tratado depois de testes verdes como falha.** É trabalho que o seu código começou e ninguém terminou. O Vitest está certo em falhar a execução.
2. **Meça a pré-condição, não o sintoma.** Uma corrida que falha uma vez em cem não se prova corrigida com cem execuções verdes. "Timers pendentes no fim: 1, depois 0" prova.
3. **Saiba o que os seus componentes agendam.** Bibliotecas que cuidam de foco, animação ou medidas muitas vezes adiam trabalho com timers ou frames de animação. Num navegador isso é correto; num teste, deixa trabalho para trás.
4. **Esvazie no relógio real, no hook compartilhado.** Um `afterEach` no arquivo de setup cobre todos os testes, inclusive os que serão escritos no ano que vem.
5. **Rodar de novo não é correção.** Deixa o pipeline verde e a corrida no lugar para a próxima pessoa.

## Para onde vai daqui

Os executores de testes estão ficando mais rígidos com trabalho que sobrevive ao teste, e isso é bom: um timer pendente num teste é o mesmo tipo de bug que um listener nunca removido em produção. O próximo passo é tornar a sonda permanente: uma verificação na limpeza compartilhada que falha quando ainda há algo agendado depois do cleanup. Assim a próxima biblioteca que adiar trabalho é pega na primeira execução, em qualquer máquina, e não meses depois num runner ocupado.

---

## Leituras adicionais

- [Radix Primitives](https://www.radix-ui.com/primitives) — a biblioteca de componentes, incluindo o Dialog e o seu controle de foco
- [Padrão de diálogo WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — por que o foco entra no diálogo e volta ao fechar
- [jsdom](https://github.com/jsdom/jsdom) — o navegador simulado onde roda a maioria dos testes unitários de React
- [Event loop, timers e nextTick no Node.js](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) — a garantia de ordem em que a correção se apoia
- [Cleanup do Testing Library](https://testing-library.com/docs/react-testing-library/api/#cleanup) — o que desmonta os componentes depois de cada teste
- [Vitest](https://vitest.dev/guide/) — o executor de testes, e como ele reporta erros não tratados

---

## Sobre o autor

**Ivens Signorini** é um Engenheiro Backend Sênior com foco em sistemas distribuídos, infraestrutura de IA e APIs de alto desempenho. Trabalha principalmente em Go e TypeScript, construindo sistemas que operam em escala. Seus interesses técnicos incluem design de protocolos, padrões de concorrência e arquitetura de aplicações nativas de IA. Escreve em [signorini.cloud](https://signorini.cloud).
