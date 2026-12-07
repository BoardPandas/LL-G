---
tech: postgres
tags: [node-postgres, pg-pool, drop-database, force, 57P01, test-harness, vitest, flaky-test, unhandled-error]
severity: high
---
# pool.end() resolves before its connections close, so an immediate DROP DATABASE WITH (FORCE) can throw an uncaught pool error

## PROBLEM
A test harness that gives each test file its own database usually tears it down with
`await pool.end()` and then `DROP DATABASE ... WITH (FORCE)`. In pg-pool (3.14 measured)
`end()` resolves as soon as it has *asked* each idle client to close: it removes them from
its list and fires the callback without waiting for `client.end()` to finish. The server may
not have read the Terminate message yet.

The forced drop then terminates that backend. If the backend is cut off before it reads its
Terminate, it sends `FATAL 57P01 terminating connection due to administrator command` to a
client that is still listening. pg-pool's idle listener (still attached during removal) adds
`err.client` and re-emits the error on the **pool's** `'error'` event. A pool with no
`'error'` listener, which is normal for a test's throwaway pool, makes EventEmitter throw. The
error is uncaught, every test still passes, and the run fails anyway. Vitest blames
"whichever file was running" ("This error originated in X... doesn't mean it was thrown
inside"), so it looks like a random, unrelated flake.

It only shows when the *database server's* CPUs are busy, like a full parallel test run on a
2-CPU CI container. Busy host CPUs alone did not reproduce it (0 in 300). With the Postgres
container saturated by 24 to 32 busy connections, the drop straight after `end()` produced
pool errors 9 times in 800 drops. Waiting first produced 0 in 1,200. The longest wait was
500 ms.

Recognise it by an "Unhandled Errors" block with `code: '57P01'`, `severity: 'FATAL'`, and a
serialized `client` showing `_ending: true` and a `release` function: a pooled client that was
already closing.

## WRONG
```js
async function drop() {
  await pool.end(); // resolves before the server has seen the Terminates
  const admin = new pg.Client({ connectionString: adminUrl });
  await admin.connect();
  try {
    await admin.query(`DROP DATABASE IF EXISTS ${name} WITH (FORCE)`); // may kill a backend mid-exit
  } finally {
    await admin.end();
  }
}
```

## RIGHT
```js
async function drop() {
  await pool.end();
  const admin = new pg.Client({ connectionString: adminUrl }); // on ANOTHER database
  await admin.connect();
  try {
    // Wait for the ended connections to leave; FORCE then only hits pools nobody ended.
    const deadline = Date.now() + 5000;
    for (;;) {
      const { rows } = await admin.query(
        "SELECT count(*)::int AS n FROM pg_stat_activity WHERE datname = $1 AND backend_type = 'client backend'",
        [name],
      );
      if (rows[0].n === 0) break;
      if (Date.now() >= deadline) {
        process.stderr.write(`${name}: ${rows[0].n} connection(s) never ended; the drop forces them\n`);
        break;
      }
      await new Promise((r) => setTimeout(r, 10));
    }
    await admin.query(`DROP DATABASE IF EXISTS ${name} WITH (FORCE)`);
  } finally {
    await admin.end();
  }
}
```

## NOTES
- Keep FORCE: it still handles a pool the test never ended. Make the timeout name the
  leaker. In the case measured, that warning found three test files that never closed the
  app's singleton pool.
- Count only `backend_type = 'client backend'`, so an autovacuum worker on the database does
  not hold up the wait.
- Adding `pool.on("error", () => {})` to the throwaway pool also stops the crash, but it hides
  every other connection error too. Prevent the race; don't swallow its symptom.
- Any pool still connected at drop time takes FATAL 57P01 with nothing in flight. With an
  `'error'` listener that is just a logged line. Without one it is a crash.
