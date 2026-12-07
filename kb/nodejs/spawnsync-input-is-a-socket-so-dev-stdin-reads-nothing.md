---
tech: nodejs
tags: [child-process, spawnsync, stdin, socket, test-doubles, vacuous-test, bash]
severity: high
---
# `spawnSync({ input })` gives the child a socket, so a stand-in that reads `/dev/stdin` records nothing

## PROBLEM
Tests that run a shell script with a stand-in binary on `PATH` often check what the script sent to that binary's stdin. With Node's `spawnSync(cmd, args, { input })` the child's stdin is a **socket**, not a pipe. On Linux, re-opening `/dev/stdin` (`/proc/self/fd/0`) on a socket fails with `No such device or address`. A fake written as `stdin="$(</dev/stdin)"` prints a warning to stderr, captures an empty string and exits 0, so it records "nothing was sent" whatever was sent.

That makes "stdin is not forwarded" assertions pass vacuously. Found while proving that a script keeps `</dev/null` on a `docker compose exec -T`: the test stayed green with the redirect removed.

Reproduced on Node 26, sending `hello\n`:

```text
fd 0 of the child:  socket:[15391733]
$(</dev/stdin)      out "[]"         err "/dev/stdin: No such device or address"  status 0
cat /dev/stdin      out ""           err "/dev/stdin: No such device or address"  status 1
cat                 out "hello\n"
while read          out "[hello]"
```

## WRONG
```bash
#!/usr/bin/env bash
# fake-docker: record stdin for the test to inspect
stdin="$(</dev/stdin)"            # always empty under spawnSync({ input })
printf '%s' "$stdin" > "$RECORD_DIR/stdin"
```

## RIGHT
```bash
#!/usr/bin/env bash
# read the descriptor you were given, not the /dev/stdin path
stdin="$(cat)"
# or: while IFS= read -r line || [[ -n "$line" ]]; do ...; done
printf '%s' "$stdin" > "$RECORD_DIR/stdin"
```

## NOTES
- Prove the test can fail: remove the property once (the redirect, the guard, the reset) and watch it go red before trusting a green.
- `cat` with no argument and bash's `read` work because they read fd 0 directly instead of re-opening it by path.
- Related: [`node --test` with a glob that matches nothing exits 0](node-test-zero-match-glob-exits-zero.md), another vacuous green.
