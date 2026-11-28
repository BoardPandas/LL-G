---
tech: soc2
tags: [oneleet, code-security, monitor, rerun, scan, mcp-hub]
severity: medium
---
# Oneleet code security monitor cannot be rerun; queue a code scan and wait for its hourly run

## PROBLEM
After fixing code security findings, the obvious step is "Rerun monitor" on
"Code security findings are remediated". That monitor type has `monitorType.rerunDisabled: true`
(the portal button is greyed out; `MonitorUpdateRerun` fails). Even if it could rerun, it would
not help: the monitor only reads the latest code security scan, and scans run once a day per
repository. So a fix pushed after the daily scan keeps the monitor Alerting for up to a day,
and its SLA clock keeps running.

A second trap: `TenantGetCodeSecurityScanInfo` returns repository ids with `lastRun`/`nextRun`
but no repository names, the alerting assets' `linkUrl` only holds the rule slug, and
`CodeSecurityFindingList` (which does carry repository and commit) can exceed a 1 MB tool
result limit with no filter or paging. Mapping a repository name to its id is not possible
from those reads.

## WRONG
```text
MonitorUpdateRerun(monitor=<code-security-monitor-id>)   # refused: rerunDisabled
# or: wait and re-read the monitor every hour until tomorrow's scheduled scan
```

## RIGHT
```text
1. TenantGetCodeSecurityScanInfo()                        # ids + lastRun; lastRun before the push => stale
2. GitRepositoryCreateCodeSecurityScan(git-repository=<id>)  # HTTP 202; one per repo id
   (if the id-to-name mapping is unknown, queue every id: scans only read the default branch)
3. TenantGetCodeSecurityScanInfo()                        # lastRun now after the queue time, isScanning false
4. Wait for the monitor's next hourly run (MonitorGet: latest run createdAt after the scans),
   then MonitorAssetResultList to confirm the assets read PASSING.
```

## NOTES
- Scans took about 1 to 3 minutes; the monitor ran hourly at a fixed minute past the hour, so
  check the latest run's `createdAt` is after the scans before reading the result.
- Oneleet does not report which commit a scan covered; confirm the fix landed on the default
  branch (and deploy is irrelevant: scans read the repository, not production).
- `GitRepositoryCreateCodeSecurityScan` is a write call: get approval first where writes need it.
