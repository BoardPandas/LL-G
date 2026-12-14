---
tech: go
tags: [wails, go-mod, go-mod-tidy, macos, build]
severity: high
---
# `wails build` runs `go mod tidy` and strips deliberately kept requirements

## PROBLEM
`wails build` runs `go mod tidy` before compiling. In a module that keeps requirements tidy would drop (for tools, other GOOS builds, or pinned indirect versions), the build succeeds and silently rewrites `go.mod`/`go.sum`. Nothing fails; the working tree is just dirty, and the next "stage everything" commits the stripped module file.

Seen live: a macOS release script calling `wails build` removed about 70 lines from `go.mod`/`go.sum` (Wails CLI v2.17.1).

## WRONG
```bash
wails build -platform darwin/universal -tags production
# ...later, stage everything and commit: the stripped go.mod goes with it
```

## RIGHT
```bash
# -m skips the mod tidy step.
wails build -m -platform darwin/universal -tags production
git status --short go.mod go.sum   # must be empty after any wails build
```

## NOTES
- If a script you do not own runs `wails build`, restore afterwards: `git checkout -- go.mod go.sum`.
- Related: [A Wails binding serializes with encoding/json](wails-binding-json-tags.md).
