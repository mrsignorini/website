---
title: "Un'esecuzione di test passata in tutto che è fallita lo stesso"
date: 2026-12-17
description: "Tutti i test passati e la CI rossa: un timer di focus di una libreria di dialoghi è scattato quando il browser simulato non c'era più."
draft: true
---

Tutti i 2.423 test sono passati, e il job di CI è fallito lo stesso. L'unico indizio era una riga stampata dopo il riepilogo: un errore non gestito da una libreria di dialoghi, in un file in cui tutti i test erano diventati verdi.

## Il problema

La suite era quella del renderer di un'app desktop: componenti React testati con Vitest dentro jsdom, un browser simulato dentro Node. Sul runner condiviso della CI il job è finito così:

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

Vitest fa bene a far fallire l'esecuzione. Un errore che nessuno cattura può nascondere un bug vero, quindi conta come fallimento anche quando tutte le asserzioni sono passate.

Sul portatile la stessa suite passava. Ho eseguito quel file di test 20 volte di fila, vincolato a un solo core della CPU: 20 successi. Un errore che compare solo su una macchina carica è facile da liquidare come "CI instabile" e da rilanciare. Rilanciare avrebbe reso verde la pipeline, ma non avrebbe spiegato niente.

## Cosa sono Radix e il suo focus scope

[Radix UI](https://www.radix-ui.com/primitives) è una libreria di componenti React senza stile: dialoghi, menu, tooltip, popover. Gran parte del suo valore sta in comportamenti noiosi da fare bene, e molti riguardano il focus della tastiera.

Un buon dialogo modale segue il [pattern di dialogo WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/):

- Quando si apre, il focus entra nel dialogo, così Tab e Invio agiscono sul dialogo e non sulla pagina dietro.
- Quando si chiude, il focus torna dov'era, di solito il pulsante che lo ha aperto, così chi usa tastiera o screen reader non perde il punto.

Radix lo fa in un componente chiamato `FocusScope`. Il dettaglio che conta qui è come restituisce il focus alla chiusura. Non lo fa subito; lo programma:

```js
// @radix-ui/react-focus-scope, allo smontaggio (semplificato)
return () => {
  setTimeout(() => {
    const unmountEvent = new CustomEvent("focusScope.autoFocusOnUnmount", ...);
    container.dispatchEvent(unmountEvent);
    // ...poi riporta il focus all'elemento che lo aveva
  }, 0);
};
```

`setTimeout(..., 0)` significa "dopo che il lavoro corrente è finito". In un browser è una scelta sensata: React finisce di rimuovere il dialogo e solo dopo il focus si sposta. In un'esecuzione di test significa che c'è ancora una funzione in attesa quando il componente non c'è più.

### Contesto del sistema

```mermaid
C4Context
  title Contesto — un test di componente in jsdom

  Person(dev, "Sviluppatore", "Invia una modifica")
  System_Ext(ci, "Runner di CI", "Condiviso, spesso carico")
  System(vitest, "Vitest", "Esegue ogni file di test nel proprio ambiente")
  System_Ext(jsdom, "jsdom", "Un browser simulato dentro Node")
  System_Ext(radix, "Radix FocusScope", "Sposta il focus dentro e fuori dai dialoghi")

  Rel(dev, ci, "Avvia la pipeline")
  Rel(ci, vitest, "Esegue il job di test")
  Rel(vitest, jsdom, "Prepara e poi smonta, per file")
  Rel(radix, jsdom, "Invia eventi di focus sui suoi elementi")
```

## Come un file che passa lancia un errore

Dopo ogni test, il `cleanup()` di Testing Library smonta quello che il test ha renderizzato. Per un dialogo questo fa programmare a Radix il suo timer di focus. Quando quello è l'ultimo test del file, Vitest smonta subito dopo l'ambiente jsdom del file. Il timer e lo smontaggio fanno una gara:

```mermaid
sequenceDiagram
  participant T as File di test
  participant R as Radix FocusScope
  participant N as Coda dei timer di Node
  participant J as Ambiente jsdom

  Note over T: 1. L'ultimo test apre un dialogo e passa
  T->>R: 2. afterEach: cleanup() smonta il dialogo
  R->>N: 3. setTimeout(ripristinaFocus, 0)
  Note over T,J: 4. File finito: Vitest smonta jsdom
  T->>J: 5. Lo smontaggio rimette i globali di Node
  N->>R: 6. Il timer scatta (in ritardo, su un runner carico)
  R->>J: 7. dispatchEvent(new CustomEvent(...))
  Note over R,J: 8. Il CustomEvent è di Node, non di jsdom: TypeError
```

Il passo 8 è l'errore della CI. Allo smontaggio l'ambiente rimette i globali di Node, e Node ha un suo `CustomEvent`. Quando il timer finalmente scatta, `new CustomEvent(...)` crea la versione di Node, e il `dispatchEvent` di jsdom la rifiuta, perché accetta solo eventi della propria finestra: "parameter 1 is not of type 'Event'".

Su una macchina veloce il passo 6 avviene prima del passo 4. Il timer scatta mentre jsdom c'è ancora, niente si rompe, e nessuno scopre che il timer esisteva. Su un runner lento e condiviso a volte vince lo smontaggio.

## Dimostrare una gara che non si riproduce

Una gara che non fallisce mai in locale non si corregge guardandola fallire. Così ho smesso di provare a farla fallire e ho misurato la condizione che rende possibile il fallimento: quanti di questi timer di focus sono ancora in attesa quando il file finisce?

In una copia usa e getta delle dipendenze (mai nel repository) ho aggiunto un contatore al timer di Radix:

```js
// patch usa e getta, solo nella copia temporanea
globalThis.__radixPending = (globalThis.__radixPending || 0) + 1;
setTimeout(() => {
  globalThis.__radixPending--;
  const unmountEvent = new CustomEvent(/* ... */);
  // ...il resto invariato
}, 0);
```

Poi ho scritto una sonda: un file di test che apre un dialogo e, in `afterAll` (che gira dopo l'`afterEach` condiviso e appena prima che l'ambiente sparisca), registra il contatore:

```tsx
import { afterAll, it } from "vitest";
import { render, screen } from "@testing-library/react";
import { CancelDialog } from "./CancelDialog";

it("apre un dialogo", async () => {
  render(<CancelDialog open onConfirm={() => {}} onCancel={() => {}} />);
  await screen.findByTestId("cancel-dialog");
});

afterAll(() => {
  // scritto su file: la cattura della console del runner può perdere output tardivo
  require("fs").appendFileSync(
    "probe-out.txt",
    `PENDING_AT_TEARDOWN=${globalThis.__radixPending ?? 0}\n`,
  );
});
```

Con il setup originale il risultato era:

```text
PENDING_AT_TEARDOWN=1
```

A ogni esecuzione, su ogni macchina. Questo è il bug vero: la suite lascia sempre un timer indietro dopo l'ultimo test. Che poi si rompa o no dipende solo da chi vince la gara. Il portatile la vinceva sempre; il runner della CI a volte la perdeva.

## La correzione: far scattare il timer mentre jsdom c'è ancora

L'`afterEach` condiviso del setup dei test ora aspetta un tick dell'orologio reale dopo `cleanup()`:

```ts
import { afterEach, vi } from "vitest";
import { cleanup } from "@testing-library/react";

afterEach(async () => {
  cleanup();
  // Radix FocusScope ripristina il focus in un setTimeout(0) programmato allo
  // smontaggio. Lo lascia scattare mentre jsdom c'è ancora, sull'orologio
  // reale nel caso un test abbia lasciato attivi i timer finti.
  vi.useRealTimers();
  await new Promise((resolve) => setTimeout(resolve, 0));
});
```

La stessa sonda con il nuovo setup:

```text
PENDING_AT_TEARDOWN=0
```

Non è "aggiungere un'attesa e sperare". Si basa su una garanzia: in Node, [i timer con lo stesso ritardo girano nell'ordine in cui sono stati programmati](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick). Radix ha programmato il suo timer dentro `cleanup()`, prima del nostro, quindi quando la nostra promise si risolve la sua funzione è già stata eseguita. Non resta nessuna finestra per lo smontaggio, per quanto lenta sia la macchina.

`vi.useRealTimers()` è lì perché un test può attivare i timer finti e dimenticare di spegnerli. Con i timer finti l'attesa non finirebbe mai e tutti i test successivi si bloccherebbero.

La web app usava la stessa libreria di dialoghi con lo stesso tipo di setup, quindi la correzione è andata in entrambe le suite, non solo in quella che era fallita.

## Cosa rende buona la pulizia dei test

1. **Tratta un errore non gestito dopo test verdi come un fallimento.** È lavoro che il tuo codice ha iniziato e nessuno ha finito. Vitest fa bene a far fallire l'esecuzione.
2. **Misura la precondizione, non il sintomo.** Una gara che fallisce una volta su cento non si dimostra corretta con cento esecuzioni verdi. "Timer in attesa alla fine: 1, poi 0" sì.
3. **Sappi cosa programmano i tuoi componenti.** Le librerie che gestiscono focus, animazioni o misure spesso rimandano lavoro con timer o frame di animazione. In un browser è corretto; in un test lascia lavoro indietro.
4. **Svuota sull'orologio reale, nell'hook condiviso.** Un `afterEach` nel file di setup copre ogni test, anche quelli che verranno scritti l'anno prossimo.
5. **Rilanciare non è una correzione.** Rende verde la pipeline e lascia la gara al suo posto per la persona successiva.

## Dove si va da qui

I test runner stanno diventando più severi con il lavoro che sopravvive al test, ed è un bene: un timer in attesa in un test è lo stesso tipo di bug di un listener mai rimosso in produzione. Il passo successivo è rendere permanente la sonda: un controllo nella pulizia condivisa che fallisce quando dopo il cleanup c'è ancora qualcosa di programmato. Così la prossima libreria che rimanda lavoro viene presa alla prima esecuzione, su qualsiasi macchina, e non mesi dopo su un runner carico.

---

## Letture consigliate

- [Radix Primitives](https://www.radix-ui.com/primitives) — la libreria di componenti, incluso Dialog e la sua gestione del focus
- [Pattern di dialogo WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — perché il focus entra nel dialogo e poi torna indietro
- [jsdom](https://github.com/jsdom/jsdom) — il browser simulato in cui gira la maggior parte dei test unitari React
- [Event loop, timer e nextTick in Node.js](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) — la garanzia di ordine su cui si basa la correzione
- [Cleanup di Testing Library](https://testing-library.com/docs/react-testing-library/api/#cleanup) — cosa smonta i componenti dopo ogni test
- [Vitest](https://vitest.dev/guide/) — il test runner, e come segnala gli errori non gestiti

---

## Sull'autore

**Ivens Signorini** è un Senior Backend Engineer specializzato in sistemi distribuiti, infrastruttura AI e API ad alte prestazioni. Lavora principalmente in Go e TypeScript, costruendo sistemi che operano su larga scala. I suoi interessi tecnici includono il design dei protocolli, i pattern di concorrenza e l'architettura delle applicazioni AI-native. Scrive su [signorini.cloud](https://signorini.cloud).
