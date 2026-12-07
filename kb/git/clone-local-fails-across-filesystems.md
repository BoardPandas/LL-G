---
tech: git
tags: [git-clone, local-clone, hardlinks, cross-device, tmpfs, scratch-directories]
severity: medium
---
# `git clone --local` dies across filesystems, while a plain path clone silently falls back to copying

## PROBLEM
Cloning a local repository into a scratch directory on another filesystem (`/tmp` on tmpfs, repository on the root disk) behaves differently depending on one flag. A plain `git clone /path/to/repo dest` tries hardlinks and, when they fail, copies instead without saying so. An explicit `git clone --local` makes hardlinking mandatory and aborts:

```text
fatal: failed to create link '.../.git/objects/45/b983...': Invalid cross-device link
```

with exit 128. A script that adds `--local` "to make it faster" works on a machine where `/tmp` shares a filesystem with the repository and fails on one where it does not. If the script carries on after the failure (no `&&`, or an errexit that is not in effect), the following `cd` fails too and later commands run in the wrong directory.

Reproduced with git 2.56.1, source on xfs, destination on tmpfs:

```text
git clone --local SRC /tmp/x          -> fatal ... Invalid cross-device link (exit 128)
git clone SRC /tmp/x                  -> done (exit 0)
git clone --no-hardlinks SRC /tmp/x   -> done (exit 0)
```

## WRONG
```bash
git clone --local "$REPO" "$SCRATCH/x"
cd "$SCRATCH/x"
git checkout --quiet HEAD -- .
```

## RIGHT
```bash
# Copy explicitly when the destination may be another filesystem, and stop on failure
git clone --no-hardlinks "$REPO" "$SCRATCH/x" && cd "$SCRATCH/x" && git checkout --quiet HEAD -- .

# Or skip the clone: a worktree shares the object store and needs no hardlinks
git -C "$REPO" worktree add --detach "$SCRATCH/x" origin/main
```

## NOTES
- `stat -c %d "$REPO" "$SCRATCH"` prints two different device numbers when the paths are on different filesystems.
- The follow-on damage is described in [`set -e` does nothing in the Bash tool, so a failed `cd` runs the rest of the command in the session's directory](../claude-code/set-e-ignored-in-bash-tool-failed-cd-runs-in-session-dir.md).
