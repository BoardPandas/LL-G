---
tech: git
tags: [git, for-each-ref, ref-filter, parsing, nul]
severity: high
---
# `git for-each-ref` uses `%00` instead of `%x00` for NUL delimiters

## PROBLEM
`git log` and `git stash list` use Git's pretty-format engine, which interprets `%x00` as a NUL byte (`0x00`). `git for-each-ref` uses the `ref-filter` formatting engine instead, which does NOT decode `%x00` and outputs the literal ASCII string `%x00`. Splitting probe output on `\0` silently yields zero field boundaries or misparses refs until you inspect raw stdout.

## WRONG
```bash
git for-each-ref refs/heads --format="%(refname:short)%x00%(upstream:short)"
```

## RIGHT
```bash
git for-each-ref refs/heads --format="%(refname:short)%00%(upstream:short)"
```

## NOTES
- `pretty` commands (`git log`, `git show`, `git stash list`) keep `%x00`; `ref-filter` commands (`git for-each-ref`, `git branch --format`, `git tag --format`) require `%00`.
- Avoid inserting raw `0x00` bytes directly in source literals; express NUL checks in code as `\0`, `\u0000`, or `b'\0'`.