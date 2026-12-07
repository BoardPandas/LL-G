---
tech: biome
tags: [biome-ignore, suppression-comments, refactoring, scripted-edits, lint, docblock]
severity: medium
---
# Deleting a block by slicing to the next declaration takes that declaration's `biome-ignore` with it

## PROBLEM
A scripted deletion often cuts from the start of one function to the start of the next: `src[:start] + src[end:]`, where `end` is the index of the next `export function`. Everything between them goes, including the next symbol's leading comments: its docblock and any `// biome-ignore lint/...: reason` line directly above it. The suppression belongs to the symbol BELOW but sits textually inside the range ABOVE.

The lint error that results names the surviving symbol (`noExplicitAny` on a function whose diff added no `any`), possibly many edits later and in a file your last change did not touch, so you look in the wrong place. The lost docblock fails nothing at all.

## WRONG
```python
start = src.index("export function oldHelper")
end = src.index("export function mapRow")      # the next symbol's declaration line
src = src[:start] + src[end:]                   # also deletes mapRow's docblock and biome-ignore
```

## RIGHT
```python
import re

start = src.index("export function oldHelper")
# end the range where the next symbol's leading comment lines begin, not at its declaration
m = re.compile(r"(?:^[ \t]*(?://|/\*|\*).*\n)*^export function mapRow", re.M).search(src, start)
src = src[:start] + src[m.start():]
```
```bash
# Then confirm no comment line went with it
git diff -U0 -- path/to/file.ts | grep -E '^-\s*(//|/\*|\*)'
```

## NOTES
- The same applies to `// eslint-disable-next-line`, `// @ts-expect-error` and `// prettier-ignore`.
- To tell whether a lint failure is yours, read `git diff HEAD -- <file>` around the symbol the error names; a removed suppression line shows up there.
- Related: [Scripted bulk edits: replace(old, new, 1) hits the first occurrence, not the one you meant](../claude-code/blind-string-replace-wrong-occurrence.md).
