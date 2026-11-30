---
tech: postgres
tags: [postgres, postgres-18, skip-scan, batched-delete, retention, planner, limit, statement_timeout, explain]
severity: high
---
# A filter beside `id IN (SELECT ... LIMIT n)` lets the planner drive a batched DELETE from another index

## PROBLEM
The usual batched retention delete takes the oldest N rows by primary key and
deletes the expired ones. Written with the age filter as a sibling of the id
list, the two conditions are independent, and the planner may start from either.

On Postgres 18 it has a new way to start from the wrong one. A btree skip scan
can use an index whose leading columns are not constrained, so a unique index on
`(condition_id, device_id, window_end)` now serves `window_end < cutoff` on its
own. On a 9.4M-row append-only table, when the planner estimated that few rows
were expired, it chose a Hash Right Semi Join driven by that index: `Index
Searches: 1305`, 934 ms to match zero rows. When it estimated many, it chose the
intended nested loop on the primary key. The plan flips with the estimate.

The bad case is the middle one: many rows are expired but the estimate is low.
The skip-scan side is not bounded by the LIMIT, so each batch reads every
expired row in the table, and a pool `statement_timeout` (30 s here) cancels it.
A sweep that times out on its first batch reclaims nothing, every night.

A unit test with a mocked database cannot see any of this.

## WRONG
```sql
-- The age filter is beside the batch, so it is free to become the driving scan
DELETE FROM monitor_evaluations
 WHERE id IN (SELECT id FROM monitor_evaluations ORDER BY id LIMIT 50000)
   AND window_end < NOW() - INTERVAL '7 days';

-- Delete on monitor_evaluations
--   ->  Hash Right Semi Join
--         Hash Cond: ("ANY_subquery".id = monitor_evaluations.id)
--         ->  Subquery Scan on "ANY_subquery"
--               ->  Limit
--                     ->  Index Only Scan using monitor_evaluations_pkey ...
--         ->  Hash
--               ->  Index Scan using uniq_evaluations_window on monitor_evaluations
--                     Index Cond: (window_end < (now() - '7 days'::interval))
--                     Index Searches: 1305
-- Execution Time: 934.439 ms        (0 rows deleted)
```

## RIGHT
```sql
-- The age filter is inside the batch. It can only be applied to the LIMITed rows,
-- because a qual cannot be pushed below a LIMIT.
DELETE FROM monitor_evaluations
 WHERE id IN (
   SELECT id FROM (
     SELECT id, window_end FROM monitor_evaluations ORDER BY id LIMIT 50000
   ) oldest
   WHERE window_end < NOW() - INTERVAL '7 days');

-- Delete on monitor_evaluations
--   ->  Nested Loop
--         ->  HashAggregate
--               ->  Subquery Scan on oldest
--                     Filter: (oldest.window_end < (now() - '7 days'::interval))
--                     ->  Limit
--                           ->  Index Scan using monitor_evaluations_pkey ...
--         ->  Index Scan using monitor_evaluations_pkey on monitor_evaluations
--               Index Cond: (id = oldest.id)
-- Execution Time: 15.049 ms         (0 rows deleted)
```

## NOTES
- Check all three cases, not one. The plan was identical for no rows expired,
  some expired and every row in the batch expired only after the rewrite. For
  the cases production data cannot produce yet, a plan-only `EXPLAIN` with a
  shorter interval stands in for "rows match".
- Run the exact statement, not a paraphrase: `BEGIN; EXPLAIN (ANALYZE) DELETE
  ...; ROLLBACK;` against real data. A delete that matches nothing takes no row
  locks; one that matches rows should be checked plan-only on a busy table.
- This shape assumes ids are handed out in time order, so the head of the
  primary key is the oldest data. Measure it: here the oldest 50,000 ids spanned
  41 minutes of `window_end`. A batch that comes up short has then reached rows
  still inside the window, which is the loop's stop condition.
- Before Postgres 18 the same statement had only the primary-key plan or a
  sequential scan to choose from, so an upgrade can change a sweep that has run
  unchanged for years.
- A DELETE sweep keeps the table at a plateau but never returns disk to the OS.
  At high ingest, partition and drop instead: see
  [A shared partition maximum does not enforce tenant deletion deadlines](shared-partition-maximum-retention.md).
- Related: [Unit tests that fake the database pass SQL that Postgres rejects](fake-db-tests-pass-sql-postgres-rejects.md),
  [An indexed count does not prove ordered pagination uses the search index](indexed-count-does-not-prove-ordered-search-is-fast.md).
