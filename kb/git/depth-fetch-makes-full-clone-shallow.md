---
tech: git
tags: [fetch, depth, shallow, merge-base, rebase, worktree, ci]
severity: high
---
# `git fetch --depth=1` in a full clone hides the history of the whole clone

## PROBLEM

`--depth` is not limited to the ref you fetch. In a full clone, `git fetch --depth=1 origin <ref>` succeeds quietly and writes that ref's tip to `.git/shallow`. From then on Git treats the commit as having no parents, so every branch that contains it ends there. All worktrees share the file, so all of them are affected.

Nothing fails at the time. Later, in another branch or session, `git merge-base` finds nothing, `git diff main...branch` says "no merge base", and `git log` stops after a few commits. It looks as if history was lost.

The usual source is a CI helper script. `--depth=1` is right in a shallow CI checkout, and the damage happens when someone runs or tests the same script in their own clone.

## WRONG

```bash
# Fine in a shallow CI checkout, but truncates a developer's full clone.
git fetch --no-tags --depth=1 origin "+refs/heads/release:refs/remotes/origin/release"
```

## RIGHT

```bash
# Limit the depth only where the repository is already shallow.
depth=()
if [ "$(git rev-parse --is-shallow-repository)" = "true" ]; then
  depth=(--depth=1)
fi
git fetch --no-tags "${depth[@]}" origin "+refs/heads/release:refs/remotes/origin/release"
```

Repair a clone that was already cut short:

```bash
git rev-parse --is-shallow-repository   # true
git fetch --unshallow origin
```

## NOTES

- The older objects normally stay in the object store until garbage collection, so the repair can be quick. It does not change local branches or files.
- Test such a script against a full clone as well as a shallow one, and assert `git rev-parse --is-shallow-repository` is still `false` afterwards. In the test, clone from a `file://` URL: `git clone --depth` ignores the depth for a plain local path.
- `git fetch --depth 1` into a new, empty repository is safe, because there is no history to hide. See [`git clone --branch <ref>` rejects a commit SHA](clone-branch-rejects-sha.md).
