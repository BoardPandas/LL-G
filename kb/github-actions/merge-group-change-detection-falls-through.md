---
tech: github-actions
tags: [merge-queue, merge_group, path-filter, change-detection, ci-cost]
severity: high
---
# Change detection written for push and pull_request runs every job in merge-queue runs

## PROBLEM
Workflows often decide whether to run expensive jobs (Windows/macOS builds) with a step that diffs a range built from `github.base_ref` (pull_request) or `github.event.before` (push), and falls back to "changed=true" when no range is known. Both values are empty on a `merge_group` event, so after adding the queue trigger every queued PR runs every conditional job. Nothing fails; the queue just gets slow and expensive. It also recurs: the next person who adds a detection step copies the push/pull_request pattern.

## WRONG
```bash
range=""
if [ "$EVENT_NAME" = pull_request ] && [ -n "$BASE_REF" ]; then
  range="origin/$BASE_REF...HEAD"
elif [ "$EVENT_NAME" = push ] && [ -n "$BEFORE_SHA" ]; then
  range="$BEFORE_SHA..HEAD"
fi
changed=true   # merge_group always lands here
```

## RIGHT
```yaml
- uses: actions/checkout@v5
  with: { fetch-depth: 0 }
- env:
    QUEUE_BASE_SHA: ${{ github.event.merge_group.base_sha }}
  run: |
    # ... pull_request and push cases as before, plus:
    elif [ "$EVENT_NAME" = merge_group ] && [ -n "$QUEUE_BASE_SHA" ]; then
      range="$QUEUE_BASE_SHA..HEAD"
```

## NOTES
Keep "unknown range means run it" as the fallback; just make the queue a known range. Check every detection step when adding `merge_group`, and again whenever a new one is added.
