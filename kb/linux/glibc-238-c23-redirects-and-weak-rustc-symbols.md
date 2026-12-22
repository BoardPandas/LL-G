---
tech: linux
tags: [glibc, elf, rust, aws-lc-sys, packaging, linux]
severity: high
---
# glibc 2.38+ C23 redirects bind aws-lc-sys to GLIBC_2.38 while rustc std emits weak GLIBC_2.39 symbols

## PROBLEM

Two separate glibc version pitfalls hit Rust binaries built on modern Linux hosts (Debian 13 glibc 2.41, Fedora glibc 2.44) when targeting older distros (Ubuntu 22.04 glibc 2.35, Debian 12 glibc 2.36, EL9 glibc 2.34):

1. On glibc >= 2.38, `<features.h>` turns `_GNU_SOURCE` into `_ISOC23_SOURCE=1`, activating `__GLIBC_USE_C23_STRTOL` and redirecting `strtol` and `sscanf` to `__isoc23_strtol@GLIBC_2.38` and `__isoc23_sscanf@GLIBC_2.38`. C dependencies that `#define _GNU_SOURCE` internally (such as `aws-lc-sys`'s `bcm.c` for `syscall()`) emit **strong** (`Flags: none`) `GLIBC_2.38` dependencies even when compiled with `-std=c11`, so the binary refuses to start on older glibc.
2. Recent `rustc` `std` emits **weak** undefined references (`objdump -T` flag `w`, `.gnu.version_r` `Flags: WEAK` / `VER_FLG_WEAK`) such as `pidfd_spawnp@GLIBC_2.39` and `pidfd_getpid@GLIBC_2.39` with runtime fallbacks. `ld.so` skips `VER_FLG_WEAK` entries on older glibc and resolves them to `NULL`, but a floor checker that scans every `GLIBC_x.y` line in `objdump -T` rejects compliant Rust binaries as if they required glibc 2.39.

## WRONG

```bash
# Building aws-lc-sys on glibc >= 2.38 with no <features.h> guard emits strong
# __isoc23_sscanf@GLIBC_2.38 and __isoc23_strtol@GLIBC_2.38 dependencies.
cargo build --locked --release

# Grepping every GLIBC_x.y line fails on rustc std's weak pidfd_*@GLIBC_2.39 refs.
objdump -T "$bin" | grep -oE 'GLIBC_[0-9]+(\.[0-9]+)+' | sort -uV | tail -n 1
```

## RIGHT

```c
/* glibc-234-compat.h: lock <features.h> to POSIX 200809L before _GNU_SOURCE
 * can enable _ISOC23_SOURCE, while keeping syscall() declared. */
#if defined(__linux__) && !defined(__ASSEMBLER__) && !defined(_FEATURES_H)
#ifndef _DEFAULT_SOURCE
#define _DEFAULT_SOURCE 1
#endif
#ifndef _POSIX_C_SOURCE
#define _POSIX_C_SOURCE 200809L
#endif
#include <features.h>
#endif
```

```bash
# Pass the identical flag before every cargo build so aws-lc-sys stays cached
# and binds strtol@GLIBC_2.2.5 and __isoc99_sscanf@GLIBC_2.7.
export AWS_LC_SYS_CFLAGS="${AWS_LC_SYS_CFLAGS:+${AWS_LC_SYS_CFLAGS} }-include ${REPO_ROOT}/scripts/glibc-234-compat.h"
cargo build --locked --release

# In the floor check, skip weak undefined symbols (objdump flag `w`) before
# computing versions and offenders.
required_symbols="$(grep -vE '^[0-9a-fA-F]+[[:space:]]+w[[:space:]]' <<<"$symbols" || true)"
```

## NOTES

- Always guard the compatibility header with `!defined(__ASSEMBLER__)` so `.S` assembly files in `aws-lc-sys` still compile cleanly.
- Cross-check with `readelf -V` that any remaining `GLIBC_2.35+` entry in `.gnu.version_r` carries `Flags: WEAK`. If any strong symbol shares that version, GNU `ld` clears `VER_FLG_WEAK` and the unfiltered strong line still fails the floor check.
- If `aws-lc-sys` was previously compiled without `AWS_LC_SYS_CFLAGS`, clear its `target/release/build/aws-lc-sys` directory once so Cargo rebuilds `bcm.o` with the header.
