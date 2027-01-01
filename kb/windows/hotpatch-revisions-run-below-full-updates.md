---
tech: windows
tags: [hotpatch, msrc, cvrf, vulnerability, patching, build-revision, ubr, sql]
severity: high
---
# Hotpatch revisions run below the same-day full update, so the lowest fixing revision marks unpatched PCs as current

## PROBLEM
Microsoft's security feed (MSRC CVRF) can list two fixes for one CVE on one Windows build: a full cumulative update and a hotpatch. They are separate update lines, and the hotpatch has the **lower** revision. In the December 2026 data, one exploited critical CVE on build 26300 was fixed by:

| Update | Line | Fixed at |
|---|---|---|
| KB5143587 | hotpatch | 26300.10187 |
| KB5143579 | full update | 26300.10251 |

"The lowest revision that fixes it already contains the fix" holds within one line, not across both. A PC on the earlier full update 26300.10248 is past 10187 but does not have the fix. Taking the minimum over both lines reports it as up to date, with no error.

Synthetic fleets and fault-injection tests all passed, because they shared the wrong assumption. Comparing the result with the devices' own Windows Update scans exposed it: the scans still listed the update as needed.

## WRONG
```sql
-- One minimum across both update lines
SELECT cve_id, os_build, is_server, MIN(fixed_revision) AS fixed_revision
  FROM fixes
 GROUP BY cve_id, os_build, is_server;
-- exposed when fixed_revision > device.revision: 10187 > 10248 is false, so "current"
```

## RIGHT
```sql
WITH dev AS MATERIALIZED (
  SELECT d.*, EXISTS (
           SELECT 1 FROM fixes h
            WHERE h.os_build = d.os_build AND h.is_server = d.is_server
              AND h.fixed_revision = d.revision   -- equal, not <=
              AND h.hotpatch) AS hotpatched
    FROM devices d),
fix AS (
  SELECT cve_id, os_build, is_server,
         MIN(fixed_revision) AS any_update,
         -- fall back when only a hotpatch is listed, or the CVE drops out as NULL
         COALESCE(MIN(fixed_revision) FILTER (WHERE NOT hotpatch),
                  MIN(fixed_revision)) AS full_update
    FROM fixes
   GROUP BY cve_id, os_build, is_server)
SELECT dev.id, fix.cve_id
  FROM dev
  JOIN fix USING (os_build, is_server)
 WHERE CASE WHEN dev.hotpatched THEN fix.any_update ELSE fix.full_update END > dev.revision;
```

## NOTES
- In the CVRF document, a hotpatch remediation is identified by `SubType` containing "Hotpatch" (for example `Security Hotpatch Update`). Store that flag when parsing.
- Keep client and server apart as well: Windows 11 24H2 and Windows Server 2025 share build 26100 but number their revisions separately.
- Test a device whose revision is itself a full update's and lies between the hotpatch and the full update that fixes the CVE.
- Before trusting a "current" status, compare it with an independent source such as the device's own update scan. Ignore scans older than the device's last reported build.
