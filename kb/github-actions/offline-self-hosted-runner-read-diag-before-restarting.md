---
tech: github-actions
tags: [self-hosted-runner, offline, outage, diagnostics, diag-log, acquirejob]
severity: medium
---
# An "Offline" self-hosted runner does not say whose fault it is: read the runner's `_diag` log before restarting it

## PROBLEM
GitHub shows a self-hosted runner as **Offline** in two situations with opposite fixes:
- **Ours:** the runner service died, the host rebooted, or a library it needs went missing. Repairing or restarting on the host fixes it.
- **Theirs:** during a GitHub Actions incident the broker refuses the runner's check-ins while the agent is healthy. A restart cannot fix a 503 on GitHub's side, and it drops any job assignment that was mid-handshake.

The UI and the API do not tell them apart. During one incident `GET /repos/<owner>/<repo>/actions/runners` reported the runner `online` and then `offline` minutes apart with nothing changing on the host.

## WRONG
```bash
# Runner shows Offline -> restart it
sudo systemctl restart actions.runner.<owner>-<repo>.<name>.service
```

## RIGHT
```bash
# The runner's own log decides it
tail -40 "$(ls -t <runner-dir>/_diag/Runner_*.log | head -1)"
systemctl is-active 'actions.runner.*'
curl -s https://www.githubstatus.com/api/v2/summary.json | jq '.components[] | select(.name | test("Actions")) | {name, status}'
```
- Repeated `POST .../acquirejob failed (HTTP Status: ServiceUnavailable)` with backoff, and a `<!DOCTYPE html>` GitHub error page in the body: **theirs**. The HTML page shows the 503 came from GitHub's edge, not from DNS, a firewall or the host's network. Leave the runner alone; it retries with its own backoff.
- Unit inactive, no `Runner.Listener` process, or a fresh host uptime: **ours**.
- A .NET or OpenSSL exception at startup: **ours**, usually after an OS upgrade; see [Fedora 45 ships only OpenSSL 4](fedora-45-ships-only-openssl-4-so-a-self-hosted-actions-runner-dies-on-every.md).

## NOTES
- A self-hosted runner only polls GitHub for work. Nothing on the host can pull a queued job in while the broker is down; if a deploy cannot wait, run its steps by hand after running the same checks locally.
- A deploy job that also `needs:` a job on GitHub-hosted runners stays blocked during a hosted-pool outage even when your own runner is healthy.
