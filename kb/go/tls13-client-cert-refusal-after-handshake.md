---
tech: go
tags: [tls, tls13, mtls, client-certificate, httptrace, error-classification, failover]
severity: high
---
# TLS 1.3 reports a refused client certificate after the handshake has completed

## PROBLEM
Under TLS 1.3 the client finishes its side of the handshake before the server has checked
the client certificate. When the server rejects it, the alert arrives on the first read, after
`httptrace.TLSHandshakeDone` has already fired with a nil error. Go surfaces it as
`*net.OpError{Op: "remote error"}` (for example `remote error: tls: certificate required`).

Code that classifies an HTTP failure by "how far did we get" therefore sees "handshake done,
then the response failed" and labels a certificate refusal as a response or transport
failure. If that label drives failover or retry, a server's explicit refusal gets retried on
another endpoint, which turns "you are not allowed" into a search for an endpoint that says yes.
Under TLS 1.2 the same refusal fails inside the handshake, so tests pinned to 1.2 pass.

## WRONG
```go
// phase is the last httptrace hook that fired
switch {
case !probe.handshakeDone:
    return "handshake_failure"
default:
    return "response_failure" // a TLS 1.3 client-cert refusal lands here
}
```

## RIGHT
```go
// Check the error's type before the phase.
var opErr *net.OpError
if errors.As(err, &opErr) && opErr.Op == "remote error" {
    return "tls_alert" // the server's answer: never fail over on it
}
var certErr *tls.CertificateVerificationError
if errors.As(err, &certErr) {
    return "tls_certificate"
}
// only now fall back to the httptrace phase
```

## NOTES
Test it against a real local `httptest.NewUnstartedServer` with
`TLS.ClientAuth = tls.RequireAndVerifyClientCert` and a client presenting no or a foreign
certificate, at the default (1.3) version. See also
[transport-cannot-deliver-own-rollback](transport-cannot-deliver-own-rollback.md): never
downgrade after an authentication refusal.
