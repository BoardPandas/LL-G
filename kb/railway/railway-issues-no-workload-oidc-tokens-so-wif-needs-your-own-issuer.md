---
tech: railway
tags: [railway, oidc, workload-identity, wif, jwt, jwks, es256, openrouter, doppler]
severity: high
---
# Railway issues no workload OIDC tokens, so workload identity federation needs your own issuer

## PROBLEM
Workload identity federation (WIF) on AWS, GCP, Anthropic or OpenRouter assumes the platform mints a signed OIDC identity token for the running workload (GitHub Actions, Kubernetes and the clouds do). Railway does not: Railway staff confirmed on Central Station in March and April 2026 that running services get no workload OIDC token, env var, token file or metadata endpoint. Plans that say "switch to WIF" stall at "where does the token come from?", and there is no Railway setting to find.

The workaround is to be your own issuer: sign short-lived ES256 JWTs with a private key kept in your secret store, and publish the public key as a JWKS. Two details then fail silently:

- **Some vendors need a fetchable JWKS URL.** Anthropic's federation issuer accepted an inline JWKS; OpenRouter only fetches a URL (an explicit JWKS URL, or `jwks_uri` from `<issuer>/.well-known/openid-configuration`). An unreachable JWKS shows up as `503 temporarily_unavailable` at exchange time.
- **The access token never outlives the subject JWT.** OpenRouter caps its token at `min(900 s, subject exp)`. A 5-minute subject JWT silently yields 5-minute tokens and three times the exchanges. If you also backdate `iat` for clock skew, `exp - iat` can exceed 900 s and trip a max-lifetime check that is reported only as an undifferentiated `invalid_grant`.

## WRONG
```ts
// Waiting for a Railway-provided identity token that does not exist
const idToken = process.env.RAILWAY_OIDC_TOKEN; // undefined, always

// Self-issued, but too short and over-long at the same time
const iat = now - 30;          // backdated for skew
const exp = now + 300;         // 5-minute subject => 5-minute access tokens
// or: exp = now + 900 with the backdate => exp - iat = 930 s
```

## RIGHT
```ts
import { sign } from 'node:crypto';

// Key in the secret store (e.g. Doppler), public JWK committed and served over HTTPS,
// e.g. https://app.example.com/oidc/openrouter/jwks.json, registered as the explicit JWKS URL.
const iat = Math.floor(Date.now() / 1000) - 30;
const claims = { iss: ISSUER, sub: 'app-worker', aud: 'openrouter', iat, exp: iat + 900, jti };
const header = { alg: 'ES256', typ: 'JWT', kid }; // kid = RFC 7638 thumbprint of the public JWK
const input = `${b64url(header)}.${b64url(claims)}`;
// ES256 in a JWS is r||s (64 bytes); Node's default ECDSA encoding is DER, which no verifier accepts.
const sig = sign('sha256', Buffer.from(input), { key, dsaEncoding: 'ieee-p1363' });
```

## NOTES
- The signing key is still a standing secret: anyone holding it plus the policy id can mint tokens. What WIF buys here is that the vendor API key never leaves the vendor and each bearer dies in 15 minutes.
- A static host that 404s missing file paths (no SPA fallback for paths with an extension) makes a missing `jwks.json` fail loudly instead of serving `index.html` with a 200.
- Debug `invalid_grant` by decoding your own subject JWT and comparing `iss`/`sub`/`aud`/`exp - iat` against the policy; the vendor will not say which check failed.
- Related: `llm-integration/openrouter-wif-policy-needs-workspace-owned-key.md`.
