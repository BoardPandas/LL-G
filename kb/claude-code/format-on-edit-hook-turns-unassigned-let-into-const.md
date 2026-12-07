---
tech: claude-code
tags: [hooks, posttooluse, biome, useconst, prefer-const, formatter, edit, runtime-error]
severity: high
---
# A format-on-edit hook turns a `let` into `const` between two Edits, and the later assignment throws at runtime

## PROBLEM
A PostToolUse hook that runs `biome check --write` (or any linter whose `useConst` / `prefer-const` fix is applied automatically) after every Edit sees each intermediate state of a file. Declare a module-level `let covered = false;` in one Edit and add the code that reassigns it in a later Edit, and the hook runs in between: no assignment exists yet, so the fix rewrites the declaration to `const`. The later Edit adds `covered = true`, which throws `TypeError: Assignment to constant variable.` at runtime.

Text-based gates do not notice. Lint is clean, and test suites that read browser modules as source text (no DOM) stay green. Only loading the module showed it: the page shell failed to load in a headless browser run.

Verified with Biome 2.6.9 defaults: `let covered = false; export function isCovered() { return covered; }` becomes `const covered = false;` after `biome check --write`.

## WRONG
```js
// Edit 1: the hook runs after this and rewrites it to `const covered = false;`
let covered = false;

// Edit 2, later: now a runtime TypeError
export function markCovered() { covered = true; }
```

## RIGHT
```js
// Add the declaration and its first reassignment in the SAME Edit (or write the file in one go)
let covered = false;
export function markCovered() { covered = true; }
```
```bash
# Then confirm the hook left it alone before moving on
grep -n '^const covered' path/to/module.js && echo "the hook rewrote it"
```

## NOTES
- In TypeScript the later assignment is a compile error, so this bites plain `.js` (browser modules, scripts) hardest.
- For a browser module, a text-only test is no proof that it runs: load it against a stand-in DOM in the test, or run a real browser check.
- Same family: [$CLAUDE_FILE_PATH does not exist, and the empty expansion formats your whole repo](hook-empty-path-formats-repo.md).
