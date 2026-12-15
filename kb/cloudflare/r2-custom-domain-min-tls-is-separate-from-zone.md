---
tech: cloudflare
tags: [cloudflare, r2, custom-domain, tls, min-tls, cipher-suites, attack-surface]
severity: high
---
# R2 custom domains keep their own minimum TLS (default 1.0), ignoring the zone setting

## PROBLEM
A public R2 bucket attached to a custom domain (`files.example.com`) is served through the zone,
but its TLS termination does not follow the zone's **SSL/TLS > Edge Certificates > Minimum TLS
Version** or cipher settings. Each R2 custom domain has its own `minTLS` and `ciphers`, set only
through the R2 API, and the default is `minTLS: "1.0"` with every cipher suite allowed.

So a zone that is locked to TLS 1.2 still answers TLS 1.0 / 1.1 and CBC suites on its R2 hosts,
and attack-surface scanners report "Server accepts TLS 1.0 or TLS 1.1" and "Server accepts CBC
mode TLS cipher suites" there. Checking the zone setting shows TLS 1.2 and suggests the scanner
is wrong. Nothing in the dashboard's zone SSL pages shows the per-domain value.

## WRONG
```bash
# Raising the zone minimum and assuming every host under the zone follows it
cf zones settings edit min_tls_version --value 1.2 -z example.com
# files.example.com (an R2 custom domain) still completes a TLS 1.0 handshake
```

## RIGHT
```bash
# See each R2 custom domain's own setting
cf r2 buckets domains custom list --bucket-name my-bucket   # shows "minTLS": "1.0"

# Set it per domain (a PUT: pass --enabled true so public access stays on)
cf r2 buckets domains custom edit files.example.com --bucket-name my-bucket \
  --enabled true --min-tls 1.2 \
  --ciphers ECDHE-ECDSA-AES128-GCM-SHA256 ECDHE-ECDSA-CHACHA20-POLY1305 \
            ECDHE-RSA-AES128-GCM-SHA256 ECDHE-RSA-CHACHA20-POLY1305 \
            ECDHE-ECDSA-AES256-GCM-SHA384 ECDHE-RSA-AES256-GCM-SHA384
```

## NOTES
- Cipher names are BoringSSL format; TLS 1.3 suites are not configurable and stay on.
- Before raising the minimum, check who still uses old TLS: GraphQL
  `httpRequestsAdaptiveGroups` filtered on `clientRequestHTTPHost`, grouped by
  `clientSSLProtocol`. In the observed case there were 0 TLS 1.0/1.1 requests in 7 days.
- The edge picked up the change in under 2 minutes.
- Verify with openssl, but see `kb/tls/openssl-tls1-probe-needs-seclevel-0.md`: a default
  OpenSSL 3/4 client cannot even offer TLS 1.0, so the probe "fails" before and after the fix.
- Cloudflare docs: R2 > Public buckets > "Minimum TLS Version & Cipher Suites".
