---
tech: docker
tags: [docker, redis, tls, gosu, permissions, openssl, debian-trixie]
severity: high
---
# Official redis:8 wrapper entrypoints lose access to root-owned TLS files after gosu drops privileges, and the base image omits the openssl CLI

## PROBLEM
Wrapping the official Debian-based `redis:8` image (`debian:trixie-slim`) to enable TLS 1.3 (including OpenSSL 3.5+ post-quantum `X25519MLKEM768`) hits two separate failures that do not show up in plaintext testing:

1. **Privilege-drop `EACCES` on TLS certs:** The stock `docker-entrypoint.sh` only `chown`s the data directory (`/data`) before switching from `root` to user `redis` via `gosu redis`. A wrapper entrypoint running as `root` that writes `REDIS_TLS_CERT` and `REDIS_TLS_KEY` into `/tmp/redis-tls` under `umask 077` creates `root:root` `0700`/`0600` files. Plaintext boots never touch `/tmp/redis-tls` and succeed, then production crash-loops with `Permission denied` as soon as TLS variables are supplied.
2. **Missing `openssl` CLI at build time:** `debian:trixie-slim` ships the `libssl3t64` shared runtime library (so `redis-server` natively supports TLS 1.3 and `X25519MLKEM768`), but strips the `openssl` CLI package. A build-time assertion like `RUN openssl list -tls-groups -tls1_3 | grep -q X25519MLKEM768` fails with `openssl: not found`.

## WRONG
```dockerfile
FROM redis:8.12.0
# Fails with "openssl: not found" on debian:trixie-slim
RUN openssl list -tls-groups -tls1_3 | grep -q X25519MLKEM768
COPY --chmod=0755 entrypoint.sh /usr/local/bin/redis-tls-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/redis-tls-entrypoint.sh"]
```

```sh
#!/bin/sh
set -eu
tls_dir="/tmp/redis-tls"
umask 077
mkdir -p "$tls_dir"
printf '%s\n' "$REDIS_TLS_CERT" > "$tls_dir/server.crt"
printf '%s\n' "$REDIS_TLS_KEY" > "$tls_dir/server.key"

# docker-entrypoint.sh drops root -> redis via gosu, which cannot read root:root 0700 /tmp/redis-tls
exec docker-entrypoint.sh redis-server \
  --tls-cert-file "$tls_dir/server.crt" \
  --tls-key-file "$tls_dir/server.key"
```

## RIGHT
```dockerfile
FROM redis:8.12.0

# Install the openssl CLI explicitly before asserting TLS 1.3 PQ group support at build time
RUN apt-get update \
 && apt-get install -y --no-install-recommends openssl \
 && rm -rf /var/lib/apt/lists/* \
 && openssl list -tls-groups -tls1_3 | grep -q X25519MLKEM768

COPY --chmod=0755 entrypoint.sh /usr/local/bin/redis-tls-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/redis-tls-entrypoint.sh"]
```

```sh
#!/bin/sh
set -eu
tls_dir="/tmp/redis-tls"
umask 077
mkdir -p "$tls_dir"
printf '%s\n' "$REDIS_TLS_CERT" > "$tls_dir/server.crt"
printf '%s\n' "$REDIS_TLS_KEY" > "$tls_dir/server.key"

# Ensure the `redis` user can read the 0700/0600 TLS material after docker-entrypoint.sh runs gosu
if [ "$(id -u)" = '0' ] && id redis >/dev/null 2>&1; then
  chown -R redis:redis "$tls_dir"
fi

unset REDIS_TLS_CERT REDIS_TLS_KEY REDIS_TLS_CA
exec docker-entrypoint.sh redis-server \
  --tls-cert-file "$tls_dir/server.crt" \
  --tls-key-file "$tls_dir/server.key"
```

## NOTES
- The same pattern affects any official database image whose `docker-entrypoint.sh` drops privileges via `gosu` or `su-exec` (Postgres, Redis, MongoDB) when a wrapper entrypoint materializes secret files outside the data volume.
- Clearing `REDIS_TLS_*` from the environment before `exec` keeps PEM material out of `/proc/1/environ` after it is written to mode-0600 files.
