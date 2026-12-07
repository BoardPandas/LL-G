---
tech: claude-code
tags: [spawn-task, concurrent-sessions, shared-working-tree, worktree, deploy, git-status]
severity: high
---
# A spawned task chip can work in your own working tree, and it commits and pushes on its own

## PROBLEM
A task started from a `spawn_task` chip ran in the parent session's working directory, not in an isolated worktree, although the tool result mentioned "a fresh worktree". Two chips spawned during one feature showed up as uncommitted edits in the parent's `git status`, and one was caught mid-edit: it had deleted an export but not yet updated the test that imported it, so the parent's type check failed in code the parent had never touched.

Each chip also committed and pushed by itself. In a repository where a push to the default branch deploys, that recreated the production container and silently killed a long evaluation job the parent was running against it.

Observed in August 2026. Isolation behaviour may differ by version, so check it rather than trusting the tool result's wording.

## WRONG
```text
spawn_task(...)  -> "... in a fresh worktree"
# later, in the parent:
$ pnpm typecheck        # fails in a file you never edited
-> "fix" the failure, colliding with the chip's in-flight edit
```

## RIGHT
```bash
# After spawning, check where the chip is actually working before trusting any failure
git status --short
git worktree list                 # no new worktree means it shares your tree

# Finish production verification BEFORE spawning chips that can push,
# or confirm the target was not restarted under your job
docker inspect --format '{{.State.StartedAt}}' <container>
```

## NOTES
- A sudden dirty tree or a type error in an untouched file right after spawning is probably the chip, not your change. Do not fix it; wait or ask.
- While a chip shares the tree, commit by explicit path (`git commit -m <msg> -- <your paths>`), never `git add -A`.
- Related: [A concurrent session can move the branch under you](concurrent-session-moves-branch.md), [Parallel agents on one working tree share one index](../git/parallel-agents-share-one-index.md).
