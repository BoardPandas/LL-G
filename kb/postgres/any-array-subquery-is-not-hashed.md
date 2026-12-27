---
tech: postgres
tags: [postgres, performance, any, unnest, hash-join, query-planning]
severity: high
---
# `= ANY(ARRAY(SELECT ...))` is never hashed, so a long list is compared row by row

## PROBLEM
Postgres can hash the list in `col = ANY($1)`, but only when the array is a constant at plan time. Wrapping it in `ARRAY(SELECT ...)`, often to apply `lower()` to each element, makes it a subquery result, and every row that is filtered or rechecked is compared with the elements one at a time.

It hides well. A short list uses the index and takes milliseconds. A long one falls back to a sequential scan, or to a bitmap scan that rechecks lossy pages, and the cost becomes rows times list length. On a 550,000-row table, 100 names took 4.5 ms and 9,000 names took 5.3 s.

## WRONG
```sql
SELECT DISTINCT name, category FROM items
WHERE lower(name) = ANY(ARRAY(SELECT lower(n) FROM unnest($1::text[]) AS input(n)))
   OR external_id = ANY($2);
```

## RIGHT
```sql
SELECT name, category FROM items
JOIN (SELECT DISTINCT lower(n) AS key FROM unnest($1::text[]) AS input(n)) wanted
  ON lower(items.name) = wanted.key
UNION
SELECT name, category FROM items
WHERE external_id = ANY($2::text[]);
```

The planner can now choose index lookups for a short list and a hash join for a long one. The same 9,000 names took 0.3 s, and 100 names took 3.5 ms.

## NOTES
- `lower(name) IN (SELECT lower(n) ...) OR external_id = ANY($2)` is hashed too, but the `OR` stops it becoming a join. It scanned the whole table even for 100 names (159 ms against 3 ms). Split the `OR` into a `UNION`.
- `UNION` removes duplicate rows, as `SELECT DISTINCT` did. Use `UNION ALL` only if duplicates are acceptable.
- Test with the longest list the code can send. `EXPLAIN` on a short list shows a healthy index scan.
- `pg_stat_statements` shows this as a high `max_exec_time` beside a low `mean_exec_time`, so sort by both.
