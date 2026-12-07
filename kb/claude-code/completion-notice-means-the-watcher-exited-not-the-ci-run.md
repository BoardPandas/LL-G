---
tech: claude-code
tags: [background-tasks, monitor, notifications, ci, gh-run-watch, false-success]
severity: high
---
# A background task's "completed" notice means your watcher exited, not that the CI run finished

## PROBLEM
When you start a CI watcher as a background Bash task or a Monitor, Claude Code later delivers a notice that the task completed. That notice is about the watcher process and nothing else. If the watcher exits early for any reason, the notice still arrives, worded as completion, and it reads exactly like "the run finished".

Observed five times in one session: notices arrived one to two minutes after a workflow dispatch, worded as success, while `gh run view` showed the run still at its checkout step and the task's output files were empty. One was relayed to the user as "fully green" and had to be retracted.

## WRONG
```text
<notice: background task "watch CI" completed>
-> "CI is green, the deploy is going out."
```

## RIGHT
```bash
# After any completion notice about CI, read the run itself before saying anything
gh run view <run-id> --json status,conclusion,jobs \
  --jq '{status, conclusion, jobs: [.jobs[] | {name, status, conclusion}]}'

# For a wait under ten minutes, watch in the FOREGROUND so the answer is the tool result
# (Bash tool timeout 600000 ms; `timeout` keeps the command under that ceiling)
timeout 580 gh run watch <run-id> --exit-status; echo "exit=$?"
```

## NOTES
- Read the task's output file too: an empty file next to a "completed" notice means the watcher never watched anything.
- `gh run watch --exit-status` exits non-zero when the run fails, so the exit code carries the verdict; `timeout` exits 124 if the run is still going.
- The same rule applies to any notice about a long job started elsewhere (deploys, simulations, uploads): a notice is a prompt to check, not evidence.
- Related: [A lazy-loaded table reads as genuine empty data, not as a loading state](lazy-loaded-table-reads-as-empty-data.md), the same "report what you checked, not what you assumed" trap.
