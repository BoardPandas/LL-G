---
tech: go
tags: [net-http, httptrace, keep-alive, connection-reuse, timeout, error-classification]
severity: medium
---
# A reused keep-alive connection fires none of the DNS, connect or TLS httptrace hooks

## PROBLEM
When `http.Transport` hands a request an idle pooled connection, the only hook that fires
is `GotConn` with `Reused: true`. `DNSStart`, `ConnectStart`, `ConnectDone` and
`TLSHandshakeDone` never run. A phase tracker that assumes the request walked through DNS,
connect and TLS reads a response timeout on a reused connection as "stuck before DNS
finished" or "connect never completed", and reports a network fault that did not happen.

It only shows on the second and later requests to the same host, so a test making one
request per fresh client never sees it.

## WRONG
```go
trace := &httptrace.ClientTrace{
    DNSDone:          func(httptrace.DNSDoneInfo) { p.set(phaseDNS) },
    ConnectDone:      func(string, string, error) { p.set(phaseConnected) },
    TLSHandshakeDone: func(tls.ConnectionState, error) { p.set(phaseTLS) },
}
// a timeout with phase still "none" is classified as a DNS failure
```

## RIGHT
```go
trace := &httptrace.ClientTrace{
    GotConn: func(info httptrace.GotConnInfo) {
        if info.Reused {
            p.set(phaseTLS) // already connected and handshaken
        }
    },
    DNSDone:          func(httptrace.DNSDoneInfo) { p.set(phaseDNS) },
    ConnectDone:      func(string, string, error) { p.set(phaseConnected) },
    TLSHandshakeDone: func(tls.ConnectionState, error) { p.set(phaseTLS) },
}
```

## NOTES
Test with one client making two requests to a server that answers the first and stalls the
second, counting calls with `atomic.Int32` (a plain counter in the handler races under -race).
