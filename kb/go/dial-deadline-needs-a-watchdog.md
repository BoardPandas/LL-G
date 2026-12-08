---
tech: go
tags: [gorilla-websocket, tls, dial, timeout, watchdog, context, goroutine]
severity: high
---
# A context-bounded dial can still overrun its deadline by minutes, so guard it with a watchdog

## PROBLEM
`websocket.Dialer.HandshakeTimeout`, a `net.Dialer.Timeout` and a context deadline all bound a
gorilla/websocket dial on paper. In the field one dial sat 627 s inside `Dial` with a 45 s
`HandshakeTimeout`, then returned a bare `context deadline exceeded` (what
`tls.Conn.HandshakeContext` returns when its context fires). The deadline fired on time; the
call did not return, because the goroutine was parked in a socket read that did not unblock when
the connection was closed underneath it. Nothing was logged, nothing retried, and the peer that
was waiting for this side (a signaling relay with a 60 s pairing window) had long given up.

A context only asks the callee to stop. When the callee is blocked in a syscall that ignores the
close, the caller waits as long as the syscall does.

## WRONG
```go
conn, _, err := websocket.DefaultDialer.Dial(url, header) // "bounded" by HandshakeTimeout
if err != nil {
    return fmt.Errorf("dial: %w", err) // reached 10 minutes later
}
```

## RIGHT
```go
// One attempt: the deadline asks, the watchdog enforces.
func boundedDial(parent context.Context, url string, h http.Header, timeout, grace time.Duration) (*websocket.Conn, error) {
    ctx, cancel := context.WithTimeout(parent, timeout)
    results := make(chan result)       // unbuffered: handed over only to a waiting caller
    abandoned := make(chan struct{})
    go func() {
        defer cancel()
        d := websocket.Dialer{HandshakeTimeout: timeout,
            NetDialContext: (&net.Dialer{Timeout: timeout}).DialContext}
        c, _, err := d.DialContext(ctx, url, h)
        select {
        case results <- result{c, err}:
        case <-abandoned:
            if c != nil { _ = c.UnderlyingConn().Close() } // late success: close it bare
        }
    }()
    watchdog := time.NewTimer(timeout + grace)
    defer watchdog.Stop()
    select {
    case r := <-results:
        return r.conn, r.err
    case <-watchdog.C:
        close(abandoned)
        return nil, errDialAbandoned
    case <-parent.Done():
        close(abandoned)
        return nil, parent.Err() // shutdown is not a timeout
    }
}
// Caller: retry with backoff inside a budget well under the peer's wait window,
// never start an attempt with too little time left, and log each attempt by host only.
```

## NOTES
- The abandoned goroutine lives until its syscall returns; that is one leaked goroutine per stuck
  attempt, bounded by the attempt count, and far better than a host that never connects.
- Don't retry an HTTP 4xx upgrade refusal; do retry network, TLS, timeout and 5xx failures.
- If the relay redeems a single-use credential after the 101, a retry after a half-completed
  attempt is refused rather than seated twice; check that before adding retries.
- Parent the attempt to the worker context (see `detached-context-turns-shutdown-into-timeout.md`)
  and test with an injected dial that ignores its context and blocks until released.
