---
tech: supportforge
tags: [check-ci, local-ci, timing, logs, var-tmp, mkdtemp, parallel, worktree, performance]
severity: medium
---
# Leftover check:ci temp dirs are failed runs only, so their timings mislead

## PROBLEM
`scripts/check-ci/run.mjs` writes each run's step logs under a `mkdtemp` directory
(`$TMPDIR/check-ci-*`, `/var/tmp` on the shared box) and deletes it when the run
passes, keeping it only on failure. The directories you find later are therefore a
sample of failed runs: slow, flaky or killed ones. Per-step durations computed from their
log timestamps overstate how long check:ci takes and point at the wrong steps.

The real cost had a different cause. A full check:ci took a median of about 17 minutes
because it ran every job and matrix leg one after another. Wall time equalled the sum of
the steps, on a 32-core box that sat mostly idle. Since 4.34.20 legs run in parallel, each
in its own git worktree, and a full run takes about 5-7 minutes. The legs can't share one
tree: the API shards all write `coverage/coverage-final.json`, and several jobs rebuild
`packages/rmm-contracts/dist` while others read it.

## WRONG
```bash
# "Which check:ci steps are slow?" -- from whatever logs are lying around
for f in /var/tmp/check-ci-*/logs/*.log; do stat -c '%W %Y %n' "$f"; done
```

## RIGHT
```bash
# Measure: rerun, and read the summary check:ci prints (every step with its time)
pnpm run check:ci            # parallel; --jobs 1 for the old serial, live run
# Or mine history: Bash tool_use -> tool_result timestamps in the session transcripts
# (~/.claude/projects/<project>/*.jsonl) for commands containing `check:ci`.
```

## NOTES
- Also kept between runs: `~/.cache/supportforge-check-ci/leg-durations.json`, the last
  time of each leg, used to start the slowest legs first.
- Parallel legs use per-leg checkouts, so coverage paths are rebased between them; see
  LL-G `kb/jest/sharded-coverage-across-separate-checkouts.md`.
