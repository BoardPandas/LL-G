---
tech: tls
tags: [openssl, tls, tls1.0, tls1.1, seclevel, s_client, verification, false-negative]
severity: high
---
# `openssl s_client -tls1` fails against a server that accepts TLS 1.0 unless SECLEVEL is 0

## PROBLEM
OpenSSL 3.x and 4.x at the default security level (1 or higher) will not offer TLS 1.0 or
TLS 1.1 at all: every cipher usable with those versions is disabled at SECLEVEL >= 1. So
`openssl s_client -tls1` (or `-tls1_1`) ends with no cipher, `Cipher is (NONE)`, whether or
not the server accepts TLS 1.0.

That is a silent false negative. A check meant to prove "TLS 1.0 is off" passes before you
change anything, and the server looks fixed while a scanner keeps reporting it. With OpenSSL
4.1.0 the failing output can even print `Protocol: TLSv1.3`, which looks like the server
upgraded you.

## WRONG
```bash
echo | openssl s_client -connect files.example.com:443 -servername files.example.com -tls1
# New, (NONE), Cipher is (NONE)   <- the client refused to offer TLS 1.0, server untested
```

## RIGHT
```bash
# Lower the client's security level so it actually offers TLS 1.0 / 1.1
echo | openssl s_client -connect files.example.com:443 -servername files.example.com \
  -tls1 -cipher 'DEFAULT:@SECLEVEL=0'
# Server accepts:  Cipher is ECDHE-RSA-AES128-SHA
# Server refuses:  ... tlsv1 alert protocol version ... SSL alert number 70

# CBC suites on TLS 1.2: offer only CBC, expect alert 40 (handshake failure) once removed
echo | openssl s_client -connect files.example.com:443 -servername files.example.com \
  -tls1_2 -cipher 'ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:AES128-SHA'
```

## NOTES
- Run the SECLEVEL=0 probe **before** the fix as well, and confirm it succeeds. A probe that
  never succeeded proves nothing afterwards.
- The `New, TLSv1.0, Cipher is ...` line names the cipher's protocol family, not the version
  negotiated. A `-tls1_1` handshake can print `TLSv1.0` there.
- Related: `kb/cloudflare/r2-custom-domain-min-tls-is-separate-from-zone.md`.
