# Review of Loaders Usage in Starfx

Note: _This article originated from a technical discussion assisted by AI, and was manually reviewed and refined for clarity and accuracy._

## How we use `schema.loaders` — a field report

### 1. Named loaders as a global notification bus

The most immediately striking thing is that we treat loaders as a **named, shared signal system**, not just something attached to a fetch action.

We have a **`"live:any"`** loader that every CRUD thunk sets — it's the global "something is happening right now" indicator. Any component just observes that single id:

```ts
// In patchOnce thunk:
yield* schema.update(schema.loaders.start({ id: "live:any", message: "updating" }));
// ... async work ...
yield* schema.update(schema.loaders.success({ id: "live:any" }));
// or
yield* schema.update(schema.loaders.error({ id: "live:any", message: result.error.message }));
```

This is extremely ergonomic — no prop drilling, no context, no extra state atom.

---

### 2. `meta` as a payload carrier

The **`meta` field** is where things get really interesting. We use it as an in-band payload channel:

```ts
// Warn the UI with a server-supplied message + a hint for how long to show it
schema.loaders.success({
  id: "ts:warning",
  message: warningMessage,
  meta: warningCode === "EXPENSE_INVOICED_PERIOD"
    ? { displayTime: 9000 }
    : {},
})
```

The component reading this loader can decide to show a `notify()` for 9 seconds instead of the default 3. Meta carries **display intent** from the saga layer to the UI layer cleanly.

Another example: compound loaders tracking multi-widget loading state:

```ts
// A "pseudoLoader" for the heatmap — aggregates 3 separate widget readiness signals into one loader
const newMeta = {
  ...meta,
  [`${sender}_isLoading`]: theLoaValue, // e.g. rangebar_isLoading: false
};
// When all 3 are false → mark loader success
```

The `meta` object becomes a **typed accumulator** for cross-widget coordination, all inside a single loader entry. Beautiful.

---

### 3. Semantic namespaced loader IDs

We don't just use action-derived IDs. We invented a convention of **`prefix:topic`** IDs:

| ID pattern | Meaning |
|---|---|
| `"live:any"` | Global activity indicator |
| `"ts:warning"` | Toast warning (with optional `meta.displayTime`) |
| `patched:${tableName}` | "A patch just completed for this table" |
| `posted:${tableName}` | "A post just completed for this table" |
| `${triggerKey}:${validatorKey}` | Per-field validation result |
| `pseudoLoaderOfTimesheetForm` | Tracks DataGrid loading state (not an API call!) |

The `patched:/posted:` loaders are **ephemeral** — they're set to `success` and then immediately `resetByIds` after 100ms, acting like a one-shot event trigger:

```ts
yield* schema.update([schema.loaders.success({ id: `patched:${tableName}`, meta: { done: true } })]);
yield* sleep(100);
yield* schema.update([schema.loaders.resetByIds([`patched:${tableName}`])]);
```

---

### 4. Composite loader selector — aggregating many loaders into one view

We have a selector that reads **6-7 initial loaders** and derives a single rolled-up status for the app's boot screen:

```ts
export const select_loa_of_initial_tables = (state) => {
  const isSuccess = Object.values(theObject).every(l => l.status === "success");
  const isLoading = Object.values(theObject).some(l => l.status === "loading");
  const percent = ((cnt - (cnt - cntSuccess)) / cnt) * 100;
  // ...
  return { status, isLoading, isSuccess, percent, lastRun, lastSuccess, ... }
};
```

This percent-of-loaders pattern gives a **progress bar** for free.

---

### 5. Custom hooks — `useLoaderSuccess`, [useLoaderError](cci:1://file:///home/vlad/kao_project/src/statefx/hooks/generic.tsx:162:0-173:1), [useLoaderStarting](cci:1://file:///home/vlad/kao_project/src/statefx/hooks/generic.tsx:175:0-186:1)

We use `useLoaderSuccess` from `starfx/react` directly. We also added two complementary hooks locally:

```ts
export function useLoaderError(
  cur: Pick<LoaderState, "status">,
  onError: () => any,
) {
  const prev = useRef(cur);
  useEffect(() => {
    if (prev.current.status !== "error" && cur.status === "error") {
      onError(); // fires only on the transition INTO error
    }
    prev.current = cur;
  }, [cur.status]);
}

export function useLoaderStarting(
  cur: Pick<LoaderState, "status">,
  onStarting: () => any,
) { /* same pattern, triggers on → "loading" */ }
```

These follow the **exact same transition-based pattern** as starfx's `useLoaderSuccess` — only firing on the edge transition, not while the status is held. This makes them safe to use inside effects without needing extra deduplication logic.

[useLiveTable](cci:1://file:///home/vlad/kao_project/src/statefx/hooks/generic.tsx:592:0-684:1) wires these together at a higher level:

```ts
useLoaderSuccess(loaderLiveState, handleLiveSuccess);
```

Where `liveLoaderId` is a `"${triggerBaseName}:live"` loader that the server-sent-events worker sets to `success` whenever new data arrives. The live table re-fetches automatically, and uses `meta.withEndingMessage` to optionally show a "data was updated" notification.

---

### 6. [useLoaderSelector](cci:1://file:///home/vlad/kao_project/src/statefx/hooks/generic.tsx:51:0-70:1) — stable fallback shape

We have a wrapper that guarantees a stable non-null shape even when the loader hasn't been created yet:

```ts
export function useLoaderSelector<S>(id: string): TStableLoaderState {
  // always returns { status: "idle", message: "", lastRun: 0, lastSuccess: 0, meta: {} }
  // instead of undefined, which prevents destructuring crashes in consumers
}
```

---

### Personal take

Loaders are understated and have far more potential than they first appear. Once you realize loaders are just a keyed state table with lifecycle semantics, they become a **lightweight, zero-dependency event system** that works perfectly across saga ↔ component boundaries. The `patched:${tableName}` "pulse" pattern is probably our most creative use — pure event signaling with no extra infrastructure.

`meta` is already typed at the interface level via  
`LoaderItemState<M extends Record<string, unknown>>`.

This keeps it flexible enough to support anything from a minimal `{}` to a rich structured payload without enforcing a specific shape. In practice, callsite-level narrowing provides sufficient type safety.

So far, I haven’t encountered a real-world case that required stricter `meta` typing. If that ever became necessary, it would likely make sense to address it at the thunk level.
