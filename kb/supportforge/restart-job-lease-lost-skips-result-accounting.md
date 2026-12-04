---
tech: supportforge
tags: [rmm, jobs, lease, restart, reboot, macos, patching, result-accounting, postgres]
severity: high
---
# A job that restarts its own machine ends LEASE_LOST, and the lease sweep skips result accounting

## PROBLEM
Some leased jobs restart the endpoint they run on, for example `shutdown -r now` or
`softwareupdate --install <label> --restart`. These often kill the agent before it
can post its result.

The execution then stays `running` until the maintenance sweep (`reclaimLostLeases`)
marks it `failed` with `LEASE_LOST`. The sweep is only a status update. It does not
run the result accounting a reported result goes through, so:
- the patch evidence never records "reboot requested";
- the restart chain looks like it failed;
- follow-ups (verify after reconnection, re-prompt) are planned as though nothing
  happened, or not planned at all.

A restart that succeeded is counted as a failure, and nothing logs an error. It also
can't be reproduced in tests that mock the agent's report, because the mock always
reports.

## WRONG
```ts
// Trust the execution's final status: LEASE_LOST means the job failed.
if (execution.status === 'failed') markChainFailed(chainId);
```

## RIGHT
```sql
-- On each follow-up tick, before planning: adopt a lost run as "reboot requested"
-- when the device has booted since that run started.
WITH lost AS (
  SELECT DISTINCT ON (COALESCE(s.source_execution_id, e.id))
         COALESCE(s.source_execution_id, e.id) AS chain_id, e.started_at
    FROM rmm_job_executions e
    JOIN rmm_computer_systems cs ON cs.device_id = e.device_id
    LEFT JOIN rmm_mac_patch_schedule s ON s.job_id = e.job_id
   WHERE e.status = 'failed' AND e.result_code = 'LEASE_LOST'
     AND e.finished_at > now() - interval '14 days'
     AND cs.last_boot_at > e.started_at            -- the restart happened
     AND (s.kind = 'reboot' OR <job is an owner-authorized install>)
   ORDER BY COALESCE(s.source_execution_id, e.id), e.started_at DESC
)
INSERT INTO rmm_mac_patch_evidence (install_execution_id, outcome, updated_at)
SELECT chain_id, 'reboot_requested', started_at FROM lost
ON CONFLICT (install_execution_id) DO UPDATE
   SET outcome = EXCLUDED.outcome, updated_at = EXCLUDED.updated_at
 WHERE rmm_mac_patch_evidence.verified_at IS NULL
   AND rmm_mac_patch_evidence.outcome = ANY('{unknown,pending_reboot,user_deferred}')
   AND rmm_mac_patch_evidence.updated_at < EXCLUDED.updated_at;  -- never overwrite a later result
```

## NOTES
- Adopt only jobs whose purpose is to restart. A plain install that ends LEASE_LOST
  after a reboot is still unexplained.
- Evidence the device reports itself, such as the last boot time, is what makes this
  safe. Without a boot after the start, LEASE_LOST is a real loss.
- Guard against overwriting a verified or later result. The verify step after
  reconnection still has the final say.
- Give jobs that wait on a person (for example a "Restart now / Later" dialog) a
  longer lease timeout. Otherwise the sweep reclaims a job that is still waiting for
  an answer.
