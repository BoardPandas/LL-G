---
tech: postgres
tags: [postgres, major-upgrade, pg_dump, full-text-search, tsvector, stemmer]
severity: high
---
# A major upgrade can change the text-search stemmer, so stored tsvector columns silently stop matching

## PROBLEM
A stored `tsvector` column holds words already shortened by the old major's stemmer. Dump and restore (or `pg_upgrade`) carries those values across unchanged, while `to_tsquery` on the new server shortens the search word with the new stemmer. Where the two differ, the search returns nothing, with no error.

The usual upgrade checks cannot see it: row counts and table checksums match precisely because the stale values were copied faithfully, and common words still work. Moving from 18 to 19 (English configuration), "emergency" and "evening" matched 0 rows in a 550,000-row table until about 1,200 rows were rebuilt. Words ending in "-ologist" and forms of "universe" and "organize" were also affected.

The release notes list the stemmer change under "Functions", not in the "Migration" section.

## WRONG
```sql
-- After the restore: counts and checksums match, so the upgrade is called done.
SELECT count(*) FROM articles;
SELECT count(*) FROM articles WHERE search_vector @@ plainto_tsquery('english', 'emergency'); -- 0
```

## RIGHT
```sql
-- Find rows whose stored value differs from what this server would build now.
-- Use the exact expression from your trigger or writer.
SELECT count(*) FROM articles
WHERE search_vector IS DISTINCT FROM to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''));

-- Rebuild only those rows.
UPDATE articles
SET search_vector = to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''))
WHERE search_vector IS DISTINCT FROM to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''));
```

## NOTES
- Read all of the release notes for "stemmer", "Snowball" and "text search", not only the migration section.
- `UPDATE t SET title = title` rebuilds a row only if its trigger fires on every update. A trigger with `WHEN (OLD.title IS DISTINCT FROM NEW.title)` skips it.
- A dump and restore recomputes `GENERATED ... STORED` columns and rebuilds expression indexes. `pg_upgrade` copies the files, so check those too.
