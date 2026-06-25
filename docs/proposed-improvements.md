# Yomitan — Proposed improvement issues

Drafted after a read-through of the codebase (MV3, ~83k LOC ext/js). Each issue is written to be pasteable into GitHub. Findings were verified against the current `master`/branch source; severity is stated honestly (several are modest, none are speculative).

Themes: **performance** (1–3), **stability** (4–5), **code safety / toolchain** (6–8).

---

## 1. perf: replace O(n²) dictionary-entry dedup in `Translator._getDictionaryEntries` with a Map index

**Labels:** `performance`, `kind/enhancement`, `area/dictionary`

### Problem

`_getDictionaryEntries` builds the merged result set for a lookup. When a database entry's `id` has already been seen, it locates the existing entry with a **linear scan over all entries so far**, and each scan also does a `.some()` over that entry's definitions:

`ext/js/language/translator.js:271-319`

```js
if (ids.has(id)) {
    const existingEntryInfo = this._findExistingEntry(dictionaryEntries, id); // O(n)
    ...
}
```

```js
_findExistingEntry(dictionaryEntries, id) {
    for (const [index, entry] of dictionaryEntries.entries()) {
        if (entry.definitions.some((definition) => definition.id === id)) { // O(defs)
            return {existingEntry: entry, existingIndex: index};
        }
    }
    return null;
}
```

This is O(n²·d) in the number of accumulated entries `n` and definitions per entry `d`, on the scan→popup critical path.

### Why it matters

For most lookups `n` is small, so this is rarely visible. It becomes measurable for highly-inflected words and lookups that hit many overlapping dictionaries (lots of duplicate `id`s being merged), exactly the cases where users already wait longest.

### Proposed fix

Maintain a `Map<number, number>` from definition `id` → entry index alongside the existing `ids` Set, so the lookup is O(1). The only subtlety is the `splice(existingIndex, 1, …)` replacement path (line 287) and pushes, which shift indices — update the map on those mutations, or store a reference to the entry and recompute the index only when a splice actually happens.

### Acceptance criteria

- `_findExistingEntry` no longer scans linearly per duplicate id.
- Existing translator unit tests (`test/translator*.test.js`) pass unchanged.
- Add a bench case in `benches/` covering a word with many duplicate-id merges.

---

## 2. perf: avoid redundant per-character DOM re-evaluation in `TextScanner._constrainTextSource`

**Labels:** `performance`, `kind/enhancement`, `area/scanning`

### Problem

When an include/exclude selector is configured, the scanned text source is shrunk **one character at a time**, re-running `getNodesInRange()` and selector matching on every iteration:

`ext/js/language/text-scanner.js:1629-1644`

```js
_constrainTextSource(textSource, includeSelector, excludeSelector, layoutAwareScan) {
    let length = textSource.text().length;
    while (length > 0) {
        const nodes = textSource.getNodesInRange();
        if ((includeSelector !== null && !everyNodeMatchesSelector(nodes, includeSelector)) ||
            (excludeSelector !== null && anyNodeMatchesSelector(nodes, excludeSelector))) {
            --length;
            textSource.setEndOffset(length, false, layoutAwareScan);
        } else { break; }
    }
}
```

For a long scan range that straddles an excluded element, this can iterate dozens–hundreds of times, each doing a DOM range walk + `matches()` per node.

### Why it matters

Runs on the scan path whenever include/exclude selectors are active (e.g. touch scanning uses `touchEventExcludeSelector` by default, and users can set custom selectors). Each iteration triggers DOM work and, with `layoutAwareScan`, layout reads.

### Proposed fix

Shrink to the **node boundary** rather than per character: when the current node set fails, drop back to the end offset of the last passing node in one step instead of decrementing length by 1. Note that the predicate is **not monotonic** (a non-matching node can sit in the middle of the range), so a naive binary search is unsafe — iterate by node, not by binary partition. Cache `node.matches(selector)` results within a single constrain call since the same nodes are re-tested repeatedly.

### Acceptance criteria

- Same final constrained text source for existing scanning tests.
- Iteration count bounded by node count, not character count.

---

## 3. perf: reduce per-scan allocation on the mouse-move hot path

**Labels:** `performance`, `kind/enhancement`, `area/scanning`

### Problem

`getTextSourceContent` clones the text source and materializes a string on every scan tick:

`ext/js/language/text-scanner.js` (`getTextSourceContent`)

```js
const clonedTextSource = textSource.clone();
clonedTextSource.setEndOffset(length, false, layoutAwareScan);
...
return clonedTextSource.text();
```

During an active mouse/touch scan this fires very frequently, allocating a clone + a string each time and adding GC pressure. Relatedly, `_getExcludeSelectorForPointerType` rebuilds a concatenated selector string per pointer event (`text-scanner.js:1650`).

### Why it matters

Sustained allocation on a 1-per-pointer-move path is the kind of thing that causes scan jank/GC pauses on lower-end devices and long pages, even though no single call is expensive.

### Proposed fix

- Precompute the touch exclude-selector string once (e.g. in `prepare()`/on option change) instead of per event.
- Investigate reusing a single scratch clone, or a non-cloning bounds-only path, where the full string isn't needed.

### Acceptance criteria

- No behavior change in scanning results.
- A `benches/` case (or manual profiler trace) showing reduced allocations per scan tick.

---

## 4. stability (MV3): register all service-worker event listeners synchronously at startup

**Labels:** `bug`, `stability`, `area/background`, `manifest-v3`

### Problem

MV3 service workers are torn down when idle and restarted by an incoming event. For the restarting event to be delivered, its listener must be registered **synchronously during the first tick** of the worker script. Yomitan does this correctly for the core listeners — `_prepareInternalSync()` is called before any `await` and registers `onMessage`, `onCommand`, `onInstalled`, permissions, and the `globalThis` message listeners (`ext/js/background/backend.js:289-291`).

However, several listeners are attached **after** `await`s in `_prepareInternal()`:

- `this._attachOmniboxListener()` → `chrome.omnibox.onInputEntered.addListener(...)` — `backend.js:335`
- context-menu `chrome.contextMenus.onClicked.addListener(...)` via `_applyOptions('background')` → `_setupContextMenu()` — `backend.js:333`
- `this._clipboardMonitor.on('change', …)` — `backend.js:342`

These run only after `optionsUtil.prepare()`, `dictionaryDatabase.prepare()`, template fetch, etc. have resolved.

### Why it matters

If the service worker is **cold-started by** an omnibox entry or a context-menu click, the corresponding listener may not be attached yet when the event fires, so the **first** such interaction after an idle teardown can be silently dropped. (Message-driven wakeups are safe — `_onMessageWrapper` already queues on `_prepareCompletePromise` — this issue is specifically the non-message entry points.)

### Proposed fix

Register the omnibox and context-menu `onClicked` listeners synchronously in `_prepareInternalSync()` (top-level, before awaits), and have their handlers defer to `_prepareCompletePromise` before doing work — mirroring the existing `_onMessageWrapper` pattern. Keep the context-menu _item_ creation in `_applyOptions` (that's not the event listener), but the click listener itself should be attached once, synchronously.

### Acceptance criteria

- All `addListener` calls for events that can wake the worker are reachable synchronously on first script execution.
- Handlers gracefully await readiness instead of assuming `this._options` is populated.
- Manual test: trigger an omnibox lookup / context-menu lookup after forcing the worker to stop (`chrome://serviceworker-internals` or `await chrome.runtime` idle) and confirm the first interaction works.

---

## 5. stability: quota-aware error handling and recovery for large dictionary imports

**Labels:** `stability`, `kind/enhancement`, `area/dictionary`

### Problem

Bulk writes during dictionary import surface only a generic abort error:

`ext/js/data/database.js:615`

```js
transaction.onabort = () => reject(new Error("Transaction aborted"));
```

There's no specific handling for `QuotaExceededError`, and `bulkAdd` (`database.js:119`, `dictionary-database.js:580`) writes fixed-size chunks with no adaptive back-off. When a large dictionary import hits the storage quota or a transaction aborts mid-way, the user gets an opaque failure and a partially-populated store.

### Why it matters

Large dictionaries (hundreds of MB) are common in this ecosystem, and import failures are a recurring support pain. A bare "Transaction aborted" gives the user no actionable signal and no automatic recovery.

### Proposed fix

- Detect `QuotaExceededError` specifically (check `error?.name`) and surface a distinct, actionable message ("storage quota exceeded — free space or remove dictionaries").
- On quota/abort during a chunked write, retry with a smaller chunk size (halving back-off) before giving up.
- On any failed import, ensure the partially-written dictionary is rolled back / removable so the DB isn't left inconsistent.

### Acceptance criteria

- Quota errors are distinguishable from generic aborts in the import UI.
- A simulated quota failure (mockable in `test/database*.test.js`) triggers the smaller-chunk retry path.

---

## 6. ci: enable test coverage reporting (the coverage tool is a dependency but never runs)

**Labels:** `kind/enhancement`, `area/ci`, `testing`

### Problem

`@vitest/coverage-v8` is declared in `package.json` devDependencies (and tracked by dependabot), but:

- there is no `coverage` block in `vitest.config.js` or any `test/data/*.config.json`,
- there is no `test:coverage` npm script,
- there is no coverage step in `.github/workflows/ci.yml`.

So the dependency is installed and version-bumped but never exercised — there is currently **no coverage visibility** for a ~83k-LOC codebase.

### Why it matters

Coverage data would highlight the untested critical modules (e.g. `backend.js` has no direct unit tests) and prevent regressions in test reach. The tooling cost is already paid; only the wiring is missing.

### Proposed fix

- Add a `coverage` config to vitest (v8 provider, sensible `include`/`exclude`, text + lcov reporters).
- Add a `test:coverage` script and a CI job that runs it and uploads to a reporter (Codecov/Coveralls) or at least posts a summary.
- Optionally gate on a non-regressing threshold once a baseline is established.
- Alternatively, if coverage is intentionally out of scope, **remove the unused dependency** to stop dependabot churn.

### Acceptance criteria

- `npm run test:coverage` produces a report locally.
- CI surfaces coverage (comment or upload) on PRs.

---

## 7. types: tighten TypeScript safety with `noUncheckedIndexedAccess`

**Labels:** `kind/enhancement`, `code-safety`, `types`

### Problem

`jsconfig.json` runs `strict: true` (good) but omits the modern extra-strict flags. The highest-value one for this codebase is `noUncheckedIndexedAccess`: Yomitan does heavy array/object indexing in parsers, language transforms, and the translator, where out-of-bounds access currently types as `T` instead of `T | undefined`.

(Note: `suppressImplicitAnyIndexErrors` is already `false` here, which is correct — but it is **deprecated and removed in TypeScript 6**, so the line should simply be deleted as part of this work to avoid a future config error.)

### Why it matters

`noUncheckedIndexedAccess` is exactly the flag that catches "index returned undefined" bugs in parser-heavy code — the class of latent bug most likely to hide in language-transform tables and tokenization.

### Proposed fix

- Add `"noUncheckedIndexedAccess": true` to `jsconfig.json` (and the `dev`/`test`/`benches` variants).
- Fix the resulting diagnostics (expected to be non-trivial — can be staged per-directory).
- Remove the deprecated `suppressImplicitAnyIndexErrors` line.
- Consider `noImplicitOverride` and `noUnusedParameters` as smaller follow-ups.

### Acceptance criteria

- `npm run test:ts` passes with `noUncheckedIndexedAccess` enabled.
- The deprecated compiler option is removed.

---

## 8. chore: modernize the lint/type toolchain ahead of ESLint 10 / TypeScript 6

**Labels:** `chore`, `dependencies`, `area/ci`

### Problem

Two lint plugins are unmaintained and will block a major toolchain bump:

- `eslint-plugin-header` requires a runtime monkeypatch to work with ESLint 9 — `eslint.config.js:44-45` does `header.rules.header.meta.schema = false;` referencing the open upstream issue (`Stuk/eslint-plugin-header#57`). This is fragile and likely breaks under ESLint 10.
- `eslint-plugin-eslint-comments` is the deprecated original; the maintained fork is `@eslint-community/eslint-plugin-eslint-comments`.

Separately, several foundational dev-deps are multiple majors behind (verified against the npm registry on 2026-06-25): `eslint` 9→10, `typescript` 5.7→6, `vitest`/`@vitest/coverage-v8` 3→4, `jsdom` 25→29, `eslint-plugin-unicorn` 56→69, `@stylistic/eslint-plugin` 2→5, `stylelint` 16→17, `html-validate` 9→11.

### Why it matters

The unmaintained header plugin is a latent CI breakage. The major-version backlog makes each future upgrade harder; doing a deliberate batched pass (with the plugin replacements first) de-risks it.

### Proposed fix

1. Replace `eslint-plugin-header` with a maintained header-license rule (e.g. `eslint-plugin-headers`) and drop the monkeypatch.
2. Switch to `@eslint-community/eslint-plugin-eslint-comments`.
3. Batched major upgrade: ESLint 10 + TypeScript 6 + Vitest 4 + unicorn 69, in one tracked PR series, fixing fallout per tool.

### Acceptance criteria

- No monkeypatching of plugin internals in `eslint.config.js`.
- `npm run test:js && npm run test:ts && npm run test:unit` green on the upgraded toolchain.
