# Preserving Interaction Context Across Coalesced Framework Schedulers

Interaction Contentful Paint (ICP) and Soft Navigations rely on the browser propagating an internal `InteractionContext` across asynchronous boundaries (via [TC39 `AsyncContext`](https://tc39.es/proposal-async-context/), currently backed by Task Attribution in Chromium).

For standard Web APIs—`Promise` chains, `async`/`await`, `fetch()`, `setTimeout()`, `queueMicrotask()`, and freshly posted `MessageChannel` messages—this propagation happens automatically.

However, **user-space schedulers and batching queues** commonly break attribution by **coalescing** work from a new user interaction onto an already-scheduled task or microtask that originated from an earlier (or non-interaction) context.

This document explains why that happens, presents a lightweight pattern that works in browsers **today** (before `AsyncContext.Snapshot` ships natively), walks through concrete trade-offs (including a React case study), and shows the clean upgrade path to native `AsyncContext.Snapshot`.

---

## 1. The Coalesced-Queue Problem

Most UI frameworks batch state updates and DOM writes behind a single shared flush trigger guarded by a boolean flag:

- **Coalesced macrotask loops** (`MessageChannel`, `setTimeout`): e.g. React's `Scheduler` checks `if (!isHostCallbackScheduled) port.postMessage(null)`.
- **Coalesced microtask queues** (`queueMicrotask`, `Promise.resolve().then`): e.g. `if (!isFlushPending) { isFlushPending = true; queueMicrotask(flush); }` (common in Vue, Lit, Svelte, Solid, and custom batchers).
- **Coalesced animation-frame batchers** (`requestAnimationFrame`): e.g. `if (!rafId) rafId = requestAnimationFrame(flush)`.

When a user interaction arrives while a flush is *already* pending, the framework appends the new work to its internal JavaScript queue without scheduling a new browser task. When the pending task later runs, the browser restores the context of **whoever originally scheduled that task**, not the user interaction that later added work to the queue:

```mermaid
sequenceDiagram
    participant BG as Background Task (no context)
    participant Click as User Click (InteractionContext 1)
    participant Q as Framework Queue / Scheduler
    participant DOM as Browser DOM & Paint

    BG->>Q: enqueue(hydration / idle work)
    Note over Q: No flush pending → postMessage() captures EMPTY context
    Click->>Q: enqueue(route transition / setState)
    Note over Q: Flush already pending → coalesced, no new postMessage()
    Q-->>Q: MessageChannel task fires (EMPTY context)
    Q->>DOM: commit DOM updates for route transition
    Note over DOM: No active context → DOM nodes unmarked, ICP & Soft Nav missed
```

Even if the earlier task *did* belong to a previous interaction (Interaction `#1`), coalescing Interaction `#2` into the same task causes Interaction `#2`'s DOM updates to be misattributed to Interaction `#1` (or dropped if Interaction `#1` has already been stopped by subsequent input).

---

## 2. The Pattern: Deferred `PromiseReaction` Tunnel

Until native [`AsyncContext.Snapshot`](https://tc39.es/proposal-async-context/) is available in browsers, frameworks can capture and restore the active `InteractionContext` using a **pending `Promise` with a pre-registered `.then()` reaction**.

### Why naive `Promise` storage does *not* work

A common misconception is that creating a `Promise` inside a click handler and calling `.then()` later will restore the click's context:

```js
// ❌ DOES NOT WORK
// During click:
const savedPromise = Promise.resolve(); // or new Promise(...)

// Later, inside an unattributed MessageChannel task:
savedPromise.then(() => commitDOM());   // Captures the MessageChannel's EMPTY context!
```

In both TC39 `AsyncContext` (`[[PromiseAsyncContextMapping]]` on `PromiseReaction` records) and V8's `ContinuationPreservedEmbedderData` (`NewPromiseReaction`), context is captured **at the moment `.then()` is called**—not when `new Promise()` is constructed and not when `resolve()` is called.

### What *does* work: Register `.then()` at capture time

By creating a pending `Promise`, calling `.then()` **immediately during capture**, and retaining the `resolve` function as a one-shot runner, the `PromiseReaction` captures the active context without scheduling any work yet:

```js
/**
 * Captures the current AsyncContext / Task Attribution state.
 * Returns a one-shot runner that executes `fn` in a microtask
 * with the captured context restored.
 */
function captureContext() {
  let run;
  const p = new Promise((resolve) => {
    run = resolve;
  });
  // Context is captured HERE in the PromiseReaction record.
  // No microtask is queued until `run(fn)` is called.
  p.then((fn) => fn());
  return run;
}
```

Later, from *any* unattributed task (such as a coalesced `MessageChannel` callback, timer, or `requestAnimationFrame`), invoking `run(fn)` resolves the promise, morphing that pre-registered `PromiseReaction` into a microtask with the original context restored:

```mermaid
sequenceDiagram
    participant BG as Background Task (no context)
    participant Click as User Click (InteractionContext 1)
    participant Q as Framework Queue / Scheduler
    participant Micro as Microtask Checkpoint
    participant DOM as Browser DOM & Paint

    BG->>Q: enqueue(idle work) → postMessage() [EMPTY context]
    Click->>Q: run = captureContext() [registers .then() with Context 1]
    Click->>Q: enqueue(route transition, run) [coalesced]
    Q-->>Q: MessageChannel task fires [EMPTY context]
    Q->>Q: render / diff work (can time-slice across tasks)
    Q->>Micro: run(commitDOM)
    Note over Q: Yield back to microtask checkpoint
    Micro->>DOM: commitDOM() runs with Context 1 restored
    Note over DOM: DOM nodes marked with Context 1 → same-frame paint, ICP & Soft Nav attributed
```

### Properties of this primitive

| Property | Behavior |
|---|---|
| **Works today?** | Yes — works in Chromium today via V8's `ContinuationPreservedEmbedderData` on `PromiseReaction`, and matches TC39 `AsyncContext` semantics. |
| **Zero work if cancelled** | No task or microtask is queued until `run(fn)` is invoked. If the update is cancelled or superseded, simply drop the reference to `run`. |
| **No extra frame delay** | Microtasks always drain before the browser renders the frame, so DOM commits still land in the same paint. |
| **Execution timing** | **Asynchronous (microtask)**, not synchronous. Callers must return to the microtask checkpoint before expecting `fn` to have run. |
| **Reuse** | **One-shot** by default (a `Promise` settles once). This is usually desirable to avoid holding onto stale contexts. |

---

## 3. Two Integration Strategies

Frameworks do **not** necessarily need to restore context for every internal scheduling step to support ICP and Soft Navigations. There are two main integration points, trading off scope vs. complexity:

```mermaid
flowchart LR
    U["User Interaction: captureContext()"] --> S["Coalesced Scheduler / Queue"]
    S --> A["Strategy A: Commit-Phase (restore at DOM commit + effects)"]
    S --> B["Strategy B: Scheduler-Level (restore around each task)"]
    A --> F["Future: swap to sync AsyncContext.Snapshot.run()"]
    B --> F
```

### Strategy A: Commit-Phase Restoration *(Recommended minimum for ICP / Soft Navigations)*

For ICP and Soft Navigations, browsers only read the active `InteractionContext` at **effect boundaries**—primarily DOM mutations (insertions, text updates, attribute changes) and same-document history commits (`pushState`, `replaceState`, Navigation API). Intermediate pure computation (virtual DOM diffing, reactive dependency traversal, time-sliced background rendering) does not need context.

- **Capture:** When a state update marks a batch, lane, or dirty queue entry during an interaction, store a single `captureContext()` runner for that batch/lane (deduplicated so multiple `setState()` calls in one event only capture once).
- **Render / diff:** Run normally inside the framework's existing coalesced scheduler (including time-slicing or Suspense retries).
- **Commit:** Instead of mutating the DOM directly inside the unattributed scheduler task, invoke `capturedRun(() => commitDOM())`, clear the stored runner reference, and yield out of the scheduler loop so the microtask drains immediately before any subsequent task runs.
- **Follow-up effects:** Synchronous layout effects inside `commitDOM()` automatically inherit the restored context. If the framework schedules asynchronous passive effects (e.g., `useEffect`, which routers often use to call `history.pushState()` or start follow-up `fetch()` calls), either capture a fresh runner inside `commitDOM()` or ensure passive effects do not coalesce onto an unattributed task.

**Trade-off:** Lowest overhead and fewest allocations; survives async suspension during render because the runner remains attached to the pending update until commit. However, side effects triggered directly during an unattributed render phase (rather than in the click handler or commit/effect phase) will not have context.

### Strategy B: Scheduler-Level Restoration *(General-purpose)*

If the framework wants full context propagation across *all* scheduled work—including render-phase fetches or third-party observability—capture a runner per queued task inside the scheduler itself:

- **Capture:** When `scheduleTask(callback)` is called, attach `task.runInContext = captureContext()`.
- **Dispatch:** When the coalesced `MessageChannel` / `queueMicrotask` / `rAF` tick pops `task`, invoke `task.runInContext(() => runTask(task))` and return out of the outer loop immediately so the microtask runs before popping the next task.
- **Continuation:** If `task` yields and returns a continuation, re-capture `task.runInContext = captureContext()` while still inside the restored microtask, then continue to the next task or yield to the host.

**Trade-off:** Preserves attribution everywhere (render, commit, and effects) without touching commit logic, at the cost of a microtask hop per scheduled task and making the outer scheduler loop continuation-based rather than a synchronous `while` loop.

> **Important:** In frameworks that *also* deduplicate scheduled tasks before reaching the scheduler (like React's `ensureRootIsScheduled` reusing `root.callbackNode`), Strategy B alone is not sufficient—the reconciler still needs to update the task's captured runner when a new interaction coalesces into an existing scheduled callback.

---

## 4. Case Study: React (Fiber + Scheduler)

React illustrates why understanding *all* coalescing layers matters (see [WICG/soft-navigations#93](https://github.com/WICG/soft-navigations/issues/93)).

### Two coalescing layers in React

1. **`packages/scheduler` (`MessageChannel` loop):** `Scheduler` maintains a single `MessageChannel` guarded by `isHostCallbackScheduled` / `isMessageLoopRunning`. If a background task (e.g., hydration, Suspense fallback, idle offscreen work, or a yielded render slice) already posted a message, a subsequent click's `scheduleCallback()` appends to `taskQueue` without calling `port.postMessage()` again.
2. **`react-reconciler` (`ensureRootIsScheduled`):** Even before reaching `Scheduler`, `FiberRoot` reuses a single `root.callbackNode` per priority (`existingCallbackPriority === newCallbackPriority`) and coalesces microtask scheduling via `didScheduleMicrotask`. A click update at the same priority as an already-scheduled root callback never even invokes `scheduleCallback()` again.

### Applying Commit-Phase Restoration to React

Rather than attaching promises to individual Fiber nodes, React can track runners **per lane on `FiberRoot`**, directly mirroring the existing 31-slot `root.eventTimes` array:

1. **Capture in `markRootUpdated(root, updateLane, eventTime)`:**
   - Store a parallel 31-slot array `root.contextRunners` on `FiberRoot`.
   - When an interaction lane is marked (and `root.eventTimes[laneIndex]` changed, deduplicating repeated `setState` calls in the same event), store `root.contextRunners[laneIndex] = captureContext()`.
   - Because the runner is tied to the **lane** (e.g., a `TransitionLane`), it naturally survives time-slicing, `React.lazy()`, and Suspense retries—even if intermediate render slices ran in unattributed `MessageChannel` tasks.
2. **Bypass for synchronous paths:**
   - `flushSync()` and synchronous discrete updates already execute inside the originating event handler where `InteractionContext` is active—skip the tunnel and commit synchronously as usual.
3. **Restore in `finishConcurrentRender` / `commitRoot`:**
   - Look up the runner for the committed lanes (e.g., the lane with the most recent `eventTime` among `finishedLanes`), clear the consumed slots in `root.contextRunners`, and invoke `runner(() => commitRoot(...))`.
   - **Critical invariant:** Because `commitRoot` now executes in a microtask rather than synchronously, `performConcurrentWorkOnRoot` must **yield immediately out of `Scheduler`'s `workLoop`** (and guard `root.finishedWork` against re-entrancy until the commit microtask runs) so no subsequent task in `taskQueue` runs ahead of the pending commit.
4. **Effects:**
   - `commitMutationEffects` (DOM writes) and `commitLayoutEffects` (`useLayoutEffect`) execute synchronously inside `commitRoot` and inherit the restored context automatically.
   - `flushPassiveEffects` (`useEffect`) is scheduled back through `Scheduler`; capturing a fresh runner inside `commitRoot` (or letting `Scheduler` hop through a task's runner) ensures router `history.pushState()` calls or data fetches inside `useEffect` also preserve context.

---

## 5. Pitfalls and Best Practices

1. **Always register `.then()` at capture time.**
   Storing a `Promise` object and calling `.then()` later captures the *later* task's context, not the click's.
2. **Always clear stored runners to avoid retaining `SoftNavigationContext`.**
   An unresolved `PromiseReaction` keeps the captured `InteractionContext` alive via GC reachability. Clear references immediately upon commit, lane/task cancellation, superseding update, or unmount so Chromium's soft-navigation heuristics do not stay active indefinitely.
3. **Do not break synchronous APIs.**
   Keep synchronous flush APIs (such as `flushSync`) synchronous—they already execute within the initiating event handler's context and do not need a microtask hop.
4. **Yield before the microtask drains.**
   When handing off a commit to `run(commitFn)` from inside a scheduler loop, exit the synchronous loop immediately so another queued task cannot observe uncommitted state or race ahead of the commit microtask.
5. **Deduplicate capture per batch/lane.**
   Avoid calling `captureContext()` on every individual `setState()` or reactive signal write. Capture once per dirty batch or lane per event turn to keep allocation overhead negligible.
6. **Batched multi-interaction commits.**
   If two distinct interactions coalesce into a single synchronous DOM commit, a microtask tunnel can only restore one context for the commit. Choosing the **most recent** interaction (e.g., by event timestamp) aligns well with Soft Navigations' preemption model, where the latest interaction's navigation wins. (Per-subtree attribution within a single commit requires synchronous context switching via `AsyncContext.Snapshot`.)

---

## 6. Upgrade Path: Native `AsyncContext.Snapshot`

The capture sites and per-batch/per-lane storage described above map **1-to-1** onto TC39's [`AsyncContext.Snapshot`](https://tc39.es/proposal-async-context/).

Once `AsyncContext.Snapshot` ships natively, frameworks keep the exact same capture architecture and replace the microtask tunnel with synchronous `snapshot.run()`:

```js
// With native AsyncContext.Snapshot:
// At capture time (inside click / setState):
const snapshot = new AsyncContext.Snapshot();

// At commit time (inside MessageChannel / rAF / microtask):
snapshot.run(() => commitDOM()); // Synchronous! No microtask hop or workLoop yield needed.
```

Moving to `AsyncContext.Snapshot` unlocks two additional benefits with minimal code change:
- **Synchronous restoration:** Eliminates the microtask hop and the need to yield out of a scheduler's `workLoop` before committing.
- **Per-subtree attribution in batched commits:** Because `snapshot.run()` is synchronous and nestable, a framework can even switch contexts per subtree/component during a single batched commit when multiple interactions flush in the same frame.

> **Note:** Avoid hiding `AsyncContext.Snapshot.run()` (synchronous) and the `PromiseReaction` tunnel (asynchronous microtask) behind the exact same call site unless the caller is explicitly written to handle both sync and async completion safely.
