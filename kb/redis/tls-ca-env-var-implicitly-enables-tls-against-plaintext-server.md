---
tech: redis
tags: [redis, tls, ioredis, cutover, zero-downtime, secrets]
severity: high
---
# Enabling Redis TLS whenever REDIS_TLS_CA is set breaks plaintext connections if the CA is staged before server cutover

## PROBLEM
A common convenience in Node.js `ioredis` TLS helpers is to activate TLS automatically whenever any TLS-related variable is set -- including `REDIS_TLS_CA`:

```ts
const enabled = urlUsesTls || flag === true || rawCa !== undefined;
```

During a staged production rollout, operators naturally push public CA certificates (`REDIS_TLS_CA`) into a synced secrets manager ahead of switching the Redis server to TLS, assuming clients stay plaintext while `REDIS_URL` is still `redis://` and `REDIS_TLS` is unset. Instead, every client immediately starts sending TLS `ClientHello` frames to the plaintext Redis `:6379` port. Because a plaintext Redis server treats the binary `ClientHello` as an incomplete RESP frame and never replies with a `ServerHello`, every connection hangs until `connect ETIMEDOUT` rather than failing fast with a TLS protocol error -- disguising a TLS/plaintext mismatch as a firewall, DNS, or dead-host outage.

## WRONG
```ts
export function redisTlsOptions(
  redisUrl: string,
  env: Readonly<Record<string, string | undefined>>,
) {
  const urlUsesTls = /^rediss:/i.test(redisUrl.trim());
  const flag = env.REDIS_TLS === 'true';
  const rawCa = env.REDIS_TLS_CA?.trim();

  // Staging REDIS_TLS_CA before the Redis server enables TLS flips every redis:// client
  // into TLS mode and hangs all connections with connect ETIMEDOUT.
  if (!urlUsesTls && !flag && !rawCa) return undefined;

  return { minVersion: 'TLSv1.3', ca: rawCa, rejectUnauthorized: true };
}
```

## RIGHT
```ts
export function redisTlsOptions(
  redisUrl: string,
  env: Readonly<Record<string, string | undefined>>,
) {
  const urlUsesTls = /^rediss:/i.test(redisUrl.trim());
  const flag = env.REDIS_TLS === 'true';
  const rawCa = env.REDIS_TLS_CA?.trim();

  // Gate TLS activation on the URL scheme or explicit REDIS_TLS=true only;
  // treat REDIS_TLS_CA as passive trust material so it can be staged safely before cutover.
  if (!urlUsesTls && !flag) return undefined;

  return {
    minVersion: 'TLSv1.3',
    rejectUnauthorized: true,
    ...(rawCa ? { ca: rawCa } : {}),
  };
}
```

## NOTES
- If an already-deployed helper treats `REDIS_TLS_CA` as an implicit enable trigger, never stage `REDIS_TLS_CA` in a live-synced config before the Redis server is already accepting TLS (either in dual-port mode `--port 6379 --tls-port 6380` or directly on `--port 0 --tls-port 6379`).
- Safe zero-downtime cutover order: (1) deploy Redis with TLS active alongside plaintext (dual-port), (2) push `REDIS_TLS_CA` and switch clients to `rediss://` / `REDIS_TLS=true`, (3) verify zero errors, (4) disable the plaintext port (`--port 0`).
