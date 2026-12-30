---
tech: postgres
tags: [on-conflict, upsert, wal, locking, performance, heartbeat]
severity: high
---
# ON CONFLICT DO UPDATE ... WHERE still writes to disk when it skips the row

## PROBLEM
The usual way to skip unchanged rows in an upsert is a `WHERE ... IS DISTINCT FROM` on the `DO UPDATE` arm. It does stop the new row version, so `rowCount` is 0, `ctid` does not move and `n_tup_upd` stays flat. Everything you would check says nothing was written.

Postgres locks the conflicting row *before* it evaluates that `WHERE`. The lock assigns a transaction id and writes WAL, so with `synchronous_commit = on` the commit still waits for a WAL flush. On a frequent path such as a device heartbeat, a "free" no-op upsert costs a disk flush every time.

## WRONG
```sql
INSERT INTO device_status AS s (device_id, status, reported_at)
VALUES ($1, $2, now())
ON CONFLICT (device_id) DO UPDATE
  SET status = EXCLUDED.status, reported_at = EXCLUDED.reported_at
  WHERE s.status IS DISTINCT FROM EXCLUDED.status;  -- 0 rows updated, still a lock, an xid and a flush
```

## RIGHT
```sql
-- Drop unchanged rows before they can conflict. Keep the WHERE on DO UPDATE
-- for a concurrent writer that stored the row in between.
INSERT INTO device_status AS s (device_id, status, reported_at)
SELECT r.device_id, r.status, now()
  FROM (VALUES ($1::uuid, $2::text)) AS r(device_id, status)
  LEFT JOIN device_status stored ON stored.device_id = r.device_id
 WHERE stored.device_id IS NULL
    OR stored.status IS DISTINCT FROM r.status
    OR stored.reported_at < now() - interval '1 hour'  -- optional "still alive" refresh
ON CONFLICT (device_id) DO UPDATE
  SET status = EXCLUDED.status, reported_at = EXCLUDED.reported_at
  WHERE s.status IS DISTINCT FROM EXCLUDED.status
     OR s.reported_at < EXCLUDED.reported_at - interval '1 hour';
```

## NOTES
- Prove it with the transaction id, not with row counts. In a fresh transaction, run the upsert, then `SELECT pg_current_xact_id_if_assigned() IS NOT NULL`. On PostgreSQL 18 the WRONG form returns true and the RIGHT form returns false. Put this in an integration test.
- Nothing else in that transaction may write first, or the id is already assigned and the check says nothing.
- `ON CONFLICT DO NOTHING` was not tested here.
- If the table has an "is it alive" timestamp, decide how stale it may get and check every reader before throttling it.
- The set-based form in [jsonb_populate_recordset upserts](jsonb-populate-recordset-set-based-upsert.md) needs the same pre-filter if most rows are unchanged.
- To detect rewritten rows, as opposed to a disk write, see [ctid, not xmin](detect-rewrites-with-ctid-not-xmin.md).
