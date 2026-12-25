---
tech: bash
tags: [bash, mktemp, git, tmpfs, enospc, test-harness]
severity: high
---
# Unchecked `mktemp -d` turns `git -C "$d"` into a no-op that mutates the real repo

## PROBLEM
In a bash script that creates disposable fixture repositories (common in test harnesses that disable `set -e` to count failures), `d=$(mktemp -d)` leaves `d` empty when `/tmp` runs out of space or inodes (`ENOSPC`, common on Linux tmpfs when large trees or worktrees fill `/tmp`).

Git treats an empty `-C ""` argument as a silent no-op that stays in the current working directory and exits `0`:

```bash
git -C "" rev-parse --show-toplevel
# prints the real repository root, exit 0
```

Subsequent fixture setup commands (`git -C "$d" init`, `git -C "$d" config user.email test@example.com`, `git -C "$d" config user.name test`, `git -C "$d" add .`, `git -C "$d" commit`) then execute directly against the caller's real repository, silently overwriting `.git/config` author identity and potentially staging or committing real working-tree files. Meanwhile, `"$d/file"` expands to `"/file"`, which fails with permission denied for non-root users or writes to `/` as root.

Even under `set -e`, writing `local d=$(mktemp -d)` masks the failure because `local` itself exits `0`.

## WRONG
```bash
mkrepo() {
  local d=$(mktemp -d)           # masks mktemp exit code even with set -e
  git -C "$d" init -q            # if d="", runs in CWD (the real repo)
  git -C "$d" config user.email test@example.com
  git -C "$d" config user.name "Test User"
  git -C "$d" add .
  git -C "$d" commit -qm init
}
```

## RIGHT
```bash
mkrepo() {
  local d
  d=$(mktemp -d) || { echo "mktemp failed" >&2; return 1; }
  if [ -z "$d" ] || [ ! -d "$d" ]; then
    echo "fixture directory missing" >&2
    return 1
  fi
  git -C "$d" init -q || return 1
  git -C "$d" config user.email test@example.com || return 1
  git -C "$d" config user.name "Test User" || return 1
  git -C "$d" add . || return 1
  git -C "$d" commit -qm init || return 1
}
```

## NOTES
- Declare `local d` on its own line before assigning `d=$(mktemp -d) || return 1`, because `local d=$(cmd)` discards `cmd`'s exit status in bash.
- Pair this with keeping large scratch checkouts and git worktrees off tmpfs (`/tmp`) so `mktemp -d` does not fail under inode exhaustion.
- Guard destructive cleanup too: `rm -rf "${d:?}"` prevents deleting `/` or failing silently when `d` is empty.
