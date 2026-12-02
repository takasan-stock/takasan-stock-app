# Takasan Stock Hunter Sites v1 — EARLY HUNTER Open Fix

## Problem

EARLY HUNTER does not open while the rest of the Site remains usable.

A matching defect exists in the source reference:

```jsx
{page==="early" && <EarlyPage
  rows={earlyTop}
  watchBoard={watchBoard}
  addWatch={addWatch}
/>}
```

but `EarlyPage` renders:

```jsx
<DataSourceStrip health={health} rows={rows}/>
```

without receiving `health`.

This can throw a runtime ReferenceError only when EARLY HUNTER is rendered.

## Fix

Pass the existing health object into EarlyPage:

```jsx
{page==="early" && <EarlyPage
  rows={earlyTop}
  watchBoard={watchBoard}
  addWatch={addWatch}
  health={health}
/>}
```

and accept it:

```jsx
function EarlyPage({rows,watchBoard,addWatch,health}) {
  ...
}
```

Apply the equivalent fix to the current Sites implementation.

## Scope

Do not modify:

- EARLY screening logic
- TOP20 ordering
- Snapshot source
- WATCHLIST behavior
- notification logic
- Version 21.3 receipt flow
- Render policy
- Site access mode

## Defensive behavior

EARLY HUNTER should also remain render-safe if health is temporarily unavailable.

If the Sites component permits it, use a safe null/default path for the data-source strip rather than throwing.

Do not hide real data errors; only prevent navigation from crashing.

## Acceptance tests

1. TODAY opens
2. EARLY HUNTER opens
3. EARLY TOP20 rows render
4. Data source/status strip renders without ReferenceError
5. WATCHLIST star state remains correct
6. RANKING opens
7. WATCHLIST opens
8. CHART opens
9. switching repeatedly TODAY -> EARLY -> WATCHLIST -> EARLY does not crash
10. iPad landscape no regression
11. Render request count remains 0 for normal Snapshot reads
12. notifications/Automations unchanged
13. Site remains private / 本人限定

## Save / deploy

Save as the next available Site version.

Keep private / 本人限定.

Report:
- exact root cause
- files changed
- EARLY HUNTER open result
- TOP20 render result
- navigation regression test
- Render request count
- save/deploy result
