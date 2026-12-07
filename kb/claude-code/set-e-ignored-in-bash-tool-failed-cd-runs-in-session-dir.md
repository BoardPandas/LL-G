---
tech: claude-code
tags: [bash-tool, set-e, errexit, cd, shell, destructive-commands, shared-working-tree]
severity: high
---
# `set -e` does nothing in the Bash tool, so a failed `cd` runs the rest of the command in the session's directory

## PROBLEM
Claude Code's Bash tool runs your command inside a wrapper shaped like
`eval '<your command>' < /dev/null && pwd -P >| <cwd-file>`. Bash ignores `errexit` for
every command executed on the left of an `&&` list, including commands inside a subshell
started from there. So `set -e` sets the flag (`$-` shows `e`) and then never fires: a
failing command is followed by the next one as if nothing happened.

The dangerous case is a failed `cd`. Every later line runs in the session's working
directory, which is usually the repository root. One script cloned into a scratch
directory (the clone failed), `cd`'d into it (failed), then ran `git checkout HEAD -- .`
and a `sed -i` on `package.json`. Both ran in the shared repository root and silently
reverted another session's two unstaged files. Git could not recover them: they had never
been staged, so no dangling blob existed.

Reproduced in the Bash tool (Dec 2026):

```text
$ set -e; cd /nonexistent; echo STILL-RAN; pwd
cd: /nonexistent: No such file or directory
STILL-RAN
/path/to/repo

$ ( set -e; cd /nonexistent; echo RAN )     # a subshell does not help: prints RAN
$ bash -ec 'cd /nonexistent; echo RAN'      # a new bash process does: exit 1, no RAN
```

## WRONG
```bash
set -e
git clone --local "$SRC" "$SCRATCH/x"
cd "$SCRATCH/x"
git checkout --quiet HEAD -- .     # runs in the repo root if anything above failed
sed -i 's/old/new/' package.json
```

## RIGHT
```bash
# Chain with && from the cd onward, or bail explicitly
cd "$SCRATCH/x" && git checkout --quiet HEAD -- . && sed -i 's/old/new/' package.json
cd "$SCRATCH/x" || exit 1

# Better: never depend on cwd for a destructive step; address the directory absolutely
git -C "$SCRATCH/x" checkout --quiet HEAD -- .

# Need real errexit semantics? Run the script in its own bash process
bash -euo pipefail -c '...'        # or write it to a file and run: bash -e script.sh
```

## NOTES
- Never put `git checkout -- <path>`, `git clean`, `git reset --hard` or a repo-wide formatter `--write` in a command whose working directory you have not proven.
- The wrapper can change between Claude Code versions; `set -e; false; echo RAN` tells you in one call whether errexit is in effect.
- The step that failed first here was a `git clone --local` across filesystems: see [`git clone --local` dies across filesystems](../git/clone-local-fails-across-filesystems.md).
- Related: [A concurrent session can move the branch under you, and it reads as lost work](concurrent-session-moves-branch.md).
