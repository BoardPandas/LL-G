---
tech: postgres
tags: [migrations, deploy-order, expand-contract, hot-path, job-queue, multi-service, integration-tests]
severity: high
---
# A hot-path query that names a new table needs its migration deployed first

## PROBLEM
A feature adds a table, and a shared query that every client runs (a job-lease claim, a
heartbeat, a session lookup) gains a `NOT EXISTS` or `JOIN` against it. The migration and the
code ship in one push.

If any process runs the new query before the migration has applied, the statement fails with
`relation "..." does not exist`. The failure is not limited to the new feature: every caller of
the shared query fails, so an optional feature takes down job leasing for the whole fleet.

It is not obvious because:
- Tests and local runs always apply migrations before the code, so the window never opens there.
- "Migrations run on boot" covers only the service that runs them. A second service built from
  the same commit (a worker, a WebSocket service) can start the new code first.
- A boot migration can fail or time out (a lock held by a backup, a `lock_timeout`). Where the
  runner logs that and lets the service start, the new code serves without the table.
- The feature is hidden behind an empty list or a flag, which suggests nothing reads the table.
  The shared query reads it on every call regardless.

## WRONG
```sql
-- One push: migration 0042 creates feature_requests, and the claim every agent polls
-- starts reading it in the same deploy.
SELECT j.id
FROM jobs j
WHERE j.device_id = $1
  AND j.state = 'queued'
  AND NOT EXISTS (
    SELECT 1 FROM feature_requests r        -- 42P01 until 0042 has applied
    WHERE r.job_id = j.id AND r.held
  )
FOR UPDATE SKIP LOCKED;
```

## RIGHT
```bash
# Push 1: the migration only (expand step). No code reads the table yet.
git push origin main            # commit A: 0042_feature_requests.sql

# Confirm it applied in production before anything depends on it.
psql -c "SELECT version FROM schema_migrations WHERE version = 42"
psql -c "SELECT has_table_privilege('app_role', 'feature_requests', 'SELECT')"

# Push 2: the code whose shared query names the table.
git push origin main            # commit B: claim SQL reads feature_requests
```

## NOTES
- The trigger is a new relation or column in a query that runs for callers who do not use the
  feature. A query only the new feature's own routes run can ship with its migration.
- Check privileges as well as existence. A table created by the migration role is unreadable
  to the application role until the grant (or default privilege) is in place, and that fails the
  shared query the same way.
- Before the second push, `EXPLAIN` the new statement against production to confirm it plans
  and uses the intended indexes.
- Integration tests that build a minimal schema by hand, instead of running the migrations,
  fail with the same `relation does not exist` as soon as the shared query gains the table. Add
  the table to those fixtures in the same change.
- Rolling back needs the reverse order: remove the code that reads the table first, then drop it.
- Related: [A nightly pg_dump makes boot-time migrations fail with lock_timeout on every restart](pg-dump-blocks-boot-migrations-lock-timeout.md),
  [A forward-only migration runner skips a duplicate version forever](forward-only-runner-skips-duplicate-version.md).
