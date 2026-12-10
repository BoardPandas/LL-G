---
tech: typescript
tags: [truthiness, return-type, refactor, result-object, tsc]
severity: high
---
# Changing a boolean return to a result object makes every `if (result)` true

## PROBLEM
A function returned `boolean` (delivered or not). It is changed to return a richer result,
`{ delivered: false, reason }`, so callers can say why. Every existing caller written as
`if (await push(...))` or `const ok = await push(...); if (!ok)` still compiles: an object is
always truthy and tsc does not flag truthiness checks on object types. The failure branch
becomes dead code and "never delivered" is treated as sent.

## WRONG
```ts
export async function pushLaunch(id: string): Promise<LaunchResult> { ... } // was Promise<boolean>

const pushed = await pushLaunch(id);
if (!pushed) return fail();   // never runs: { delivered: false } is truthy
```

## RIGHT
```ts
// Rename when the return shape changes, so every stale caller fails to compile.
export async function dispatchLaunch(id: string): Promise<LaunchDispatch> { ... }
// Keep a boolean wrapper under the old name only if callers truly need a boolean.

const dispatch = await dispatchLaunch(id);
if (!dispatch.delivered) return fail(dispatch.reason);
```

## NOTES
- A discriminated union (`{ delivered: true } | { delivered: false; reason }`) makes the
  correct check the only one that narrows.
- Sibling of `sync-to-async-truthy-check` (a Promise is truthy too). Grep callers either way.
