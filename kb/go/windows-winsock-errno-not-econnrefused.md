---
tech: go
tags: [windows, winsock, syscall, errno, econnrefused, error-classification]
severity: high
---
# errors.Is(err, syscall.ECONNREFUSED) is never true on Windows

## PROBLEM
On Windows a refused or unreachable TCP connect returns a Winsock error:
`WSAECONNREFUSED` (10061), `WSAENETUNREACH` (10051), `WSAEHOSTUNREACH` (10065).
`syscall.ECONNREFUSED` on Windows is an invented value outside the Winsock range, and
`syscall.Errno.Is` there maps only the permission/exist/not-exist/unsupported families.
So `errors.Is(err, syscall.ECONNREFUSED)` is false for every real refusal.

Nothing fails: the Linux tests pass, `GOOS=windows go vet` is clean, and on Windows the
classifier quietly falls through to its generic bucket. Any retry or failover keyed on
"refused" stops working on exactly the machines it was written for.

## WRONG
```go
if errors.Is(err, syscall.ECONNREFUSED) {
    return "tcp_refused"
}
```

## RIGHT
```go
// transport_errno_unix.go  (//go:build !windows)
var refusedErrnos = []syscall.Errno{syscall.ECONNREFUSED}

// transport_errno_windows.go
var refusedErrnos = []syscall.Errno{10061} // WSAECONNREFUSED

// shared
var errno syscall.Errno
if errors.As(err, &errno) && slices.Contains(refusedErrnos, errno) {
    return "tcp_refused"
}
```

## NOTES
Same for unreachable (10051, 10065 vs `ENETUNREACH`/`EHOSTUNREACH`). Prove it on a Windows
runner with a real dial to a closed local port; a synthetic `syscall.ECONNREFUSED` in the
test passes on Windows too and proves nothing.
