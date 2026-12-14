---
tech: jest
tags: [jest, integration-tests, postgres, schema, fixtures, migrations]
severity: high
---
# An integration suite that hand-builds its schema breaks when the code starts reading a new table

## PROBLEM
Some integration suites create only the tables they need in `beforeAll` instead of running
the migrations. A change added a migration for a new table and made shared code read it
(a `COALESCE` over the old table and the new one). Production and every migration-based suite
were fine, but the hand-built suites had no such table.

The failing code wrapped the query in `try/catch` and returned `null` on error. The test did
not see `relation "..." does not exist`. It saw an unrelated assertion fail far from the
cause (`expected a string, received null` on a label), and only the warn log in the CI output
named the missing table. Local unit tests with fake pools all passed.

## WRONG
```ts
beforeAll(async () => {
  await pool.query('CREATE TABLE oauth_clients (client_id text PRIMARY KEY, client_data jsonb NOT NULL)');
  // the new code also reads cimd_clients, which this suite never creates
});
```

## RIGHT
```ts
beforeAll(async () => {
  await pool.query('CREATE TABLE oauth_clients (client_id text PRIMARY KEY, client_data jsonb NOT NULL)');
  // The label lookup falls back to cached CIMD clients (migration 608).
  await pool.query('CREATE TABLE cimd_clients (client_id text PRIMARY KEY, client_data jsonb NOT NULL)');
});
```
```bash
# Before merging a change that starts reading a table, find hand-built copies of its neighbours
grep -rn "CREATE TABLE[^(]*oauth_clients" src/__tests__
```

## NOTES
- When a null or empty result fails an integration test, search the CI log for the catch
  block's warning before debugging the assertion.
- Better long term: build integration schemas from the migrations so they cannot drift.
