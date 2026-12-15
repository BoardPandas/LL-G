---
tech: github-actions
tags: [merge-queue, rulesets, gh013, branch-creation, dry-run]
severity: medium
---
# A merge-queue ruleset blocks creating the branch it targets

## PROBLEM
A ruleset with a `merge_queue` rule that names a branch which does not exist yet refuses the push that would create it (`GH013: Repository rule violations`). This surfaces when staging a dry run of a queue on a scratch branch: the ruleset goes in first, then the branch push fails, and the error reads like a permissions problem.

## WRONG
```bash
gh api -X POST repos/OWNER/REPO/rulesets --input queue-ruleset-for-scratch.json
git push origin HEAD:refs/heads/mq-dryrun   # GH013, branch never created
```

## RIGHT
```bash
git push origin HEAD:refs/heads/mq-dryrun   # create the branch first
gh api -X POST repos/OWNER/REPO/rulesets --input queue-ruleset-for-scratch.json
```

## NOTES
If the ruleset already exists, set its `enforcement` to `disabled`, push, then set it back to `active`. Delete the scratch ruleset before deleting the branch.
