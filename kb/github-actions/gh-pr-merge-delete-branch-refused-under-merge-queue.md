---
tech: github-actions
tags: [merge-queue, gh-cli, gh-pr-merge, delete-branch, rulesets, automation]
severity: medium
---
# gh pr merge --delete-branch is refused once the branch has a merge queue

## PROBLEM
After a `merge_queue` rule is added to the target branch, `gh pr merge` refuses `-d`/`--delete-branch` outright: "Cannot use `-d` or `--delete-branch` when merge queue enabled". Every script, skill and runbook that hardcodes the old landing command (`gh pr merge <n> --rebase --delete-branch`) starts failing on the day the queue is turned on. Without the flag, a method flag is accepted but ignored ("The merge strategy for main is set by the merge queue"), and the command queues the PR rather than merging it, so a caller that assumes "exit 0 means merged" moves on before the PR has landed.

## WRONG
```bash
gh pr merge "$PR" --rebase --delete-branch --match-head-commit "$SHA"
# then immediately treat the PR as merged
```

## RIGHT
```bash
# once, per repo: let GitHub delete head branches after merge
gh api -X PATCH repos/OWNER/REPO -F delete_branch_on_merge=true

gh pr merge "$PR" --auto --rebase   # queues it; the queue picks the method
# wait for state MERGED (a PR dropped from the queue counts as a failure)
gh pr view "$PR" --json state -q .state
```

## NOTES
Detect a queue before choosing the command: `gh api repos/OWNER/REPO/rules/branches/main` lists a `merge_queue` rule. Also update any automation that rebases with `--no-ff` merges: a REBASE queue flattens them.
