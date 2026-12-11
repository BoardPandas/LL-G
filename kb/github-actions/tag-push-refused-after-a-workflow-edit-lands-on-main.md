---
tech: github-actions
tags: [github-token, tags, release, workflows-permission, race, deploy-skipped]
severity: medium
---
# A release job's tag push is refused when another commit edits workflow files on main first

## PROBLEM
A CI release job that tags the commit it built, pushing with `GITHUB_TOKEN`, failed at the tag push with

```text
refusing to allow a GitHub App to create or update workflow `.github/workflows/ci.yml` without `workflows` permission
```

although the job changed no workflow file. A peer had pushed a commit that edited `.github/workflows/*.yml` to the default branch after this run checked out and about a minute before its tag push. That race was the only difference from every earlier run, whose tag pushes succeeded: GitHub appears to compare the new tag's workflow files with the current default branch, and `GITHUB_TOKEN` can never be granted the `workflows` permission. The deploy job that needs the release job was skipped, so production stayed on the previous release while the commit looked landed.

It reads as a bug in the release script. It is a race with someone else's workflow edit.

## WRONG
```bash
gh run rerun <run-id> --failed      # same refusal: the default branch still differs
```

## RIGHT
```bash
# Look for a newer commit on the default branch that touches workflows
git fetch origin && git log --oneline -5 origin/main -- .github/

# Let the newer run on main release: it contains your commit, so it tags and deploys it too
gh run list --branch main --limit 3
```

## SECOND TRIGGER: AUTO-TAGGING OLD COMMITS
The same refusal hits an auto-tag workflow that tags every `package.json` version reaching the default branch, with no race at all. After a merge-commit merge of a multi-commit pull request, each intermediate commit carries its own version, and the workflow tags each one. Commits whose `.github/workflows/*.yml` files differ from the default branch head (earlier versions of a workflow the same PR later edited) are refused; commits whose workflow files match it are tagged. Rerunning repeats it.

The script only printed a warning when a push failed, so the run was green while 4 of 11 tags were missing and the CHANGELOG compare links for those versions were broken.

```bash
# WRONG: a refused tag push still leaves the job green
git push --quiet origin "refs/tags/$tag" || echo "::warning::could not push $tag"

# RIGHT: fail the job, then create the missing tags with a token that has workflow scope,
# matching the workflow's format (annotated, same message, dated to the commit)
git push --quiet origin "refs/tags/$tag" || { echo "::error::could not push $tag"; exit 1; }
GIT_COMMITTER_DATE=$(git show -s --format=%cI "$sha") git tag -a "$tag" "$sha" -m "Release $v"
git push origin "refs/tags/$tag"      # gh login with the `workflow` scope
```

A squash merge avoids the refusal but tags only the last version, which breaks the same links.

## NOTES
- To take the race out of the release job, push tags with a token that has workflow write access (a GitHub App installation token with `workflows: write`, or a fine-grained token with Workflows read and write) instead of `GITHUB_TOKEN`.
- Rerunning a cancelled newer run deploys every commit it contains, the peer's included; check with its owner first.
- Related: [A guard that fails FIRST in `verify` skips every later step and the deploy](red-verify-skips-suite-and-deploy.md), another way a commit looks landed while production is stale.
