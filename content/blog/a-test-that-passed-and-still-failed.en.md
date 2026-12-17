---
title: "A test run that passed every test and still failed"
date: 2026-12-17
description: "Every test passed and CI was still red: a focus timer from a dialog library fired after the fake browser was gone. How to prove a race you cannot reproduce."
draft: true
---

All 2,423 tests passed, and the CI job still failed. The only clue was one line printed after the summary: an unhandled error from a dialog library, in a file whose tests had all gone green.

## The problem

The suite belonged to the renderer of a desktop app: React components tested with Vitest in jsdom, a browser simulated inside Node. On the shared CI runner the job ended like this:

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

Vitest is right to fail the run. An error that nobody catches can hide a real bug, so it counts as a failure even when every assertion passed.

On a laptop the same suite passed. I ran that one test file 20 times in a row, pinned to a single CPU core: 20 passes. A failure that shows up only on a busy machine is easy to dismiss as "flaky CI" and retry. Retrying would have made the pipeline green, but it would not have explained anything.

## What Radix and its focus scope are

[Radix UI](https://www.radix-ui.com/primitives) is a library of unstyled React components: dialogs, menus, tooltips, popovers. Most of its value is behaviour that is tedious to get right, and much of that is keyboard focus.

A good modal dialog follows the [WAI-ARIA dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/):

- When it opens, focus moves inside it, so Tab and Enter act on the dialog and not on the page behind it.
- When it closes, focus goes back to where it was, usually the button that opened it, so a keyboard or screen reader user does not lose their place.

Radix does this in a component called `FocusScope`. The detail that matters here is how it restores focus on close. It does not do it at once; it schedules it:

```js
// @radix-ui/react-focus-scope, on unmount (simplified)
return () => {
  setTimeout(() => {
    const unmountEvent = new CustomEvent("focusScope.autoFocusOnUnmount", ...);
    container.dispatchEvent(unmountEvent);
    // ...then move focus back to the element that had it
  }, 0);
};
```

`setTimeout(..., 0)` means "after the current work is done". In a browser that is a sensible choice: React finishes removing the dialog, and only then does focus move. In a test run it means there is a callback still waiting after the component is gone.

### System context

```mermaid
C4Context
  title System Context — a component test in jsdom

  Person(dev, "Developer", "Pushes a change")
  System_Ext(ci, "CI runner", "Shared, often busy")
  System(vitest, "Vitest", "Runs each test file in its own environment")
  System_Ext(jsdom, "jsdom", "A browser simulated inside Node")
  System_Ext(radix, "Radix FocusScope", "Moves focus in and out of dialogs")

  Rel(dev, ci, "Triggers the pipeline")
  Rel(ci, vitest, "Runs the test job")
  Rel(vitest, jsdom, "Sets up, then tears down per file")
  Rel(radix, jsdom, "Dispatches focus events on its elements")
```

## How a passing file throws an error

After every test, Testing Library's `cleanup()` unmounts what the test rendered. For a dialog that means Radix schedules its focus timer. When that test is the last one in the file, Vitest then tears down the jsdom environment for the file. The timer and the teardown race each other:

```mermaid
sequenceDiagram
  participant T as Test file
  participant R as Radix FocusScope
  participant N as Node timer queue
  participant J as jsdom environment

  Note over T: 1. Last test renders a dialog, assertions pass
  T->>R: 2. afterEach: cleanup() unmounts the dialog
  R->>N: 3. setTimeout(restoreFocus, 0)
  Note over T,J: 4. File done: Vitest tears down jsdom
  T->>J: 5. Teardown restores Node's own globals
  N->>R: 6. Timer fires (late, on a busy runner)
  R->>J: 7. dispatchEvent(new CustomEvent(...))
  Note over R,J: 8. CustomEvent is Node's, not jsdom's: TypeError
```

Step 8 is the error from CI. During teardown the environment puts back Node's own globals, and Node ships its own `CustomEvent`. When the timer finally runs, `new CustomEvent(...)` builds Node's version, and jsdom's `dispatchEvent` rejects it, because it only accepts events from its own window: "parameter 1 is not of type 'Event'".

On a fast machine step 6 happens before step 4. The timer runs while jsdom is still there, nothing breaks, and nobody ever learns the timer existed. On a slow, shared runner the teardown sometimes wins.

## Proving a race you cannot reproduce

A race that never fails locally cannot be fixed by watching it fail. So I stopped trying to make it fail and measured the condition that makes failure possible instead: how many of these focus timers are still pending when the file ends?

In a throwaway copy of the dependencies (never in the repository) I added a counter to Radix's timer:

```js
// throwaway patch, scratch copy only
globalThis.__radixPending = (globalThis.__radixPending || 0) + 1;
setTimeout(() => {
  globalThis.__radixPending--;
  const unmountEvent = new CustomEvent(/* ... */);
  // ...rest unchanged
}, 0);
```

Then I wrote a probe: a test file that opens one dialog and, in `afterAll`, which runs after the shared `afterEach` and just before the environment goes away, records the counter:

```tsx
import { afterAll, it } from "vitest";
import { render, screen } from "@testing-library/react";
import { CancelDialog } from "./CancelDialog";

it("opens a dialog", async () => {
  render(<CancelDialog open onConfirm={() => {}} onCancel={() => {}} />);
  await screen.findByTestId("cancel-dialog");
});

afterAll(() => {
  // written to a file: the runner's console capture can drop late output
  require("fs").appendFileSync(
    "probe-out.txt",
    `PENDING_AT_TEARDOWN=${globalThis.__radixPending ?? 0}\n`,
  );
});
```

With the original setup the result was:

```text
PENDING_AT_TEARDOWN=1
```

Every run, on every machine. That is the real bug: the suite always leaves a timer behind after the last test. Whether it then crashes is only a question of which side wins the race. The laptop always won it; the CI runner sometimes lost.

## The fix: let the timer run while jsdom is still there

The shared `afterEach` in the test setup now waits for one tick of the real clock after `cleanup()`:

```ts
import { afterEach, vi } from "vitest";
import { cleanup } from "@testing-library/react";

afterEach(async () => {
  cleanup();
  // Radix FocusScope restores focus in a setTimeout(0) scheduled on unmount.
  // Let it run while jsdom is still here, on the real clock in case a test
  // left fake timers on.
  vi.useRealTimers();
  await new Promise((resolve) => setTimeout(resolve, 0));
});
```

The same probe with the new setup:

```text
PENDING_AT_TEARDOWN=0
```

This is not "add a delay and hope". It relies on a guarantee: in Node, [timers with the same delay run in the order they were scheduled](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick). Radix scheduled its timer inside `cleanup()`, before ours, so by the time our promise resolves its callback has already run. There is no window left for teardown to slip into, however slow the machine.

`vi.useRealTimers()` is there because a test can switch on fake timers and forget to switch them off. With fake timers the wait would never resolve and every later test would hang.

The web app used the same dialog library with the same setup shape, so the fix went into both suites, not only the one that failed.

## What makes a good test teardown

1. **Treat an unhandled error after green tests as a failure.** It is work your code started and nobody finished. Vitest is right to fail the run.
2. **Measure the precondition, not the symptom.** A race that fails one time in a hundred cannot be proven fixed by a hundred green runs. "Pending timers at teardown: 1, then 0" can.
3. **Know what your components schedule.** Libraries that handle focus, animation or measurement often defer work with timers or animation frames. That is correct in a browser and leaves work behind in a test.
4. **Flush on the real clock, in the shared hook.** One `afterEach` in the setup file covers every test, including the ones written next year.
5. **Retry is not a fix.** A retry turns the pipeline green and leaves the race in place for the next person.

## Where it goes from here

Test runners are getting stricter about work that outlives a test, and that is good: a timer left pending in a test is the same kind of bug as a listener never removed in production. The next step is to make the probe permanent: a check in the shared teardown that fails when anything is still scheduled after cleanup, so the next library that defers work is caught on the first run, on any machine, not months later on a busy runner.

---

## Further reading

- [Radix Primitives](https://www.radix-ui.com/primitives) — the component library, including Dialog and its focus handling
- [WAI-ARIA dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — why focus moves into a dialog and back out
- [jsdom](https://github.com/jsdom/jsdom) — the browser simulation most React unit tests run in
- [Node.js event loop, timers and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) — the ordering guarantee the fix relies on
- [Testing Library cleanup](https://testing-library.com/docs/react-testing-library/api/#cleanup) — what unmounts your components after each test
- [Vitest](https://vitest.dev/guide/) — the test runner, and how it reports unhandled errors

---

## About the author

**Ivens Signorini** is a Senior Backend Engineer focused on distributed systems, AI infrastructure, and high-performance APIs. He works primarily in Go and TypeScript, building systems that run at scale. His technical interests include protocol design, concurrency patterns, and the architecture of AI-native applications. He writes at [signorini.cloud](https://signorini.cloud).
