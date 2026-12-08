---
tech: architecture
tags: [preferences, defaults, sparse-storage, read-time-inference, migration, silent-failure]
severity: high
---
# A store that persists only non-default values cannot keep an explicit choice of the default, so read-time inference overrides it forever

## PROBLEM
A visibility-preference store saved only departures from the default (rows exist for `hide` / `only`, never for `show`). When a new filter kind shipped, the read path inferred a value for users who had no row: "this saved preset hid similar kinds, so hide the new one too". A user who then chose `show` for the new kind wrote... nothing, because `show` is the default and is not stored. On the next read the inference ran again and the kind was hidden again. The user's choice reverted on every load, with no error anywhere.

## WRONG
```ts
function readMode(prefs, kind) {
  const saved = prefs[kind]                    // undefined for both "never chose" and "chose show"
  if (saved) return saved
  if (kind === 'newKind' && prefs.legacyPreset === 'focused') return 'hide'   // inferred on read
  return 'show'
}
```

## RIGHT
```ts
// New kinds default to the visible default; no read-time inference.
function readMode(prefs, kind) {
  return prefs[kind] ?? 'show'
}
// If a migration really must pre-hide something, do it ONCE as a write
// (a backfill that inserts rows), after which the user's later choice wins.
```

## NOTES
- Sparse "only store departures" encoding has no way to say "explicitly default". Any read-time rule that produces a non-default value for missing rows makes the default unreachable.
- Either store explicit defaults, or keep the read path a pure `saved ?? default`.
