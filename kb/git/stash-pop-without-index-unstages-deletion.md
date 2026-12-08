---
tech: git
tags: [stash, index, staged-deletion, ls-files, enoent, ci]
severity: medium
---
# `git stash pop` without `--index` turns a staged deletion back into an unstaged one

## PROBLEM
`git stash` saves both index and working tree, but `git stash pop` restores only the working tree by default. A deletion that was staged (`git rm`) comes back as a deleted-but-unstaged file, so the path is still in the index. Every scanner that enumerates `git ls-files` and reads each path then crashes with `ENOENT`, failing several unrelated CI or local check jobs at once, and the stack traces name a file nobody is editing.

## WRONG
```bash
git rm src/old-widget.tsx
git stash          # e.g. to run a check against a clean tree
git stash pop      # deletion is now unstaged; old-widget.tsx still in the index
pnpm run check     # file-length guard / source scans: ENOENT src/old-widget.tsx
```

## RIGHT
```bash
git stash pop --index           # restores the staged state too
# or, after a plain pop:
git rm --cached src/old-widget.tsx
git status --short              # ' D' (unstaged) vs 'D ' (staged) tells you which you have
```

## NOTES
- Consequence explained in [`git ls-files` still lists a deleted file until the deletion is staged](git-ls-files-lists-deleted-unstaged-files.md); this entry is one common way to get there.
- `--index` can fail to apply if the index conflicts; then re-stage by hand.
