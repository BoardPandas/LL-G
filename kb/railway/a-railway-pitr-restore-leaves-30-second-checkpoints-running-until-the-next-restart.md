---
tech: railway
tags: [railway, postgres, pitr, pgbackrest, checkpoint, wal, restore]
severity: high
---
# A Railway PITR restore leaves 30-second checkpoints running until the next restart

## PROBLEM
Railway's `postgres-ssl` image starts a point-in-time-restore replay boot with
`-c checkpoint_timeout=30s -c max_wal_size=512MB` on the `postgres` command line
(`PITR_RECOVERY_CHECKPOINT_TIMEOUT` / `PITR_RECOVERY_MAX_WAL_SIZE` in `wrapper.sh`). The
flags keep `pg_wal` small while WAL is replayed. A command-line value overrides
`postgresql.conf` and `postgresql.auto.conf`, and the server keeps it after promotion,
until the process next starts. Nothing restarts it, so a restored database that becomes
the primary checkpoints every 30 seconds indefinitely.

Nothing fails. `postgresql.auto.conf` still shows your tuning (for example `15min` and
`4GB`), so reading the file says all is well. Measured on one production database over
13.7 days: about 39,400 checkpoints, about 36 GB of WAL a day against about 12 GB after a
restart (every checkpoint forces fresh full-page images), all of it shipped to the WAL
archive, and about 133 GB a day of checkpoint data-file writes against 17 GB. A later
restore drill had three times the WAL to replay for the same period.

## WRONG
```bash
# Restore, wait for "database system is ready to accept connections",
# repoint the apps, and leave the restored service running.
cat "$PGDATA/postgresql.auto.conf"   # checkpoint_timeout = '15min'  <- not what is running
```

## RIGHT
```bash
# After the restore has promoted and before the apps connect, restart once.
railway restart -s <restored-postgres-service>
```
```sql
-- Then confirm where the running values come from.
SELECT name, setting, unit, source FROM pg_settings
 WHERE name IN ('checkpoint_timeout', 'max_wal_size');
-- source = 'configuration file'  -> your tuning is live
-- source = 'command line'        -> the restore flags are still active
```

## NOTES
- Other tells: extra `-c` flags in `/proc/1/cmdline`, an empty `sourcefile` in
  `pg_settings`, or `checkpoint complete` log lines 30 seconds apart.
- The restart does not replay again, even with `WAL_RECOVER_FROM_*` still set: the wrapper
  adds the flags only while `recovery.signal` exists, and its `.pgbackrest_restored` marker
  stops a second restore.
- The same applies on any host that runs this image, such as a standby on another platform.
- Related: [Railway PITR restore refuses a dead source](railway-pitr-restore-refuses-a-dead-source-build-it-by-hand-with-the-cluster.md).
