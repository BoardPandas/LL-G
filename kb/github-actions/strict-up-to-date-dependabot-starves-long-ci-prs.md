---
tech: github-actions
tags: [branch-protection, strict-status-checks, dependabot, auto-merge, merge-queue]
severity: medium
---
# Required up-to-date branches plus Dependabot auto-merge can keep a long-CI PR from ever landing

## PROBLEM
With "require branches to be up to date before merging" (strict required status checks) on, a PR is blocked as BEHIND after any other merge. Dependabot PRs with auto-merge land on their own schedule, so a PR whose CI takes longer than the gap between them goes BEHIND again before each rerun finishes. A PR that edits the workflow file (and so triggers every conditional job) was rebased three times without converging. Each round costs a full CI run, and the loop has no natural end.

## WRONG
```bash
# loop: rebase, push, wait ~30 min, find main moved, repeat
git rebase origin/main && git push --force-with-lease
```

## RIGHT
```bash
# Fix the cause: a merge queue tests PRs on top of each other, so "up to date" is unnecessary.
# Ruleset: add a merge_queue rule and set
#   required_status_checks.parameters.strict_required_status_checks_policy = false
# If the PR in the loop is the one adding merge_group support, turn strict off first,
# merge it at its tested head commit, then add the queue rule:
gh pr merge "$PR" --rebase --match-head-commit "$TESTED_SHA"
```

## NOTES
Merging behind is safe only when the push run on main re-tests the combined tree before deploying. See also the merge-queue entries on change detection and `--delete-branch`.
