---
tech: better-auth
tags: [jwt, jwks, oauth-provider, key-rotation, ml-dsa, post-quantum, migration]
severity: high
---
# Changing jwt() keyPairConfig.alg on an existing DB crashes signing or silently keeps the old algorithm

## PROBLEM
Switching `jwt({ jwks: { keyPairConfig: { alg } } })` to a new signing algorithm (for example `EdDSA` to `ML-DSA-65`, `ES256`, or `RS256`) on an existing database fails in two stacked ways inside `better-auth`'s `jwt()` plugin (`adapter.mjs` / `sign.mjs`):

1. **Legacy `alg IS NULL` rows crash signing and corrupt `/jwks`.** Rows created before `better-auth` 1.7 added the `jwks.alg` and `jwks.crv` columns have `alg = NULL`. `getLatestKeyByAlg(ctx, primaryAlg)` matches `k.alg == null && configAlg === alg`, and `resolveSigningKey()` falls back to `key.alg ?? getDefaultKeyAlg(options)`. The old `Ed25519` JWK is handed to `jose.importJWK(privateJwk, "<new-alg>")`, throwing a 500 on every token issuance, while `/api/auth/jwks` publishes the old public key tagged with the new `alg`.
2. **Backfilled, unexpired rows silently keep signing with the old algorithm forever.** Once `alg` is backfilled to `'EdDSA'`, `getLatestKeyByAlg(ctx, primaryAlg)` returns `undefined`, so `resolveSigningKey()` falls back to `adapter.getLatestKey(ctx)`. Unless that old row is expired (`expiresAt <= now`) or its algorithm is also listed in `jwks.keyPairConfigs`, Better Auth reuses the old key indefinitely — OIDC discovery advertises the new algorithm while every issued JWT is still signed with the old one.

## WRONG
```ts
// Only changing the plugin option on an existing database:
// - If existing jwks.alg IS NULL: every token sign 500s in importJWK() and /jwks serves a mis-tagged key.
// - If existing jwks.alg = 'EdDSA' with expiresAt IS NULL: signing silently stays on EdDSA forever.
jwt({
  disableSettingJwtHeader: true,
  jwks: {
    keyPairConfig: { alg: "ML-DSA-65" as unknown as "EdDSA" },
  },
});
```

## RIGHT
Ship a migration that backfills `alg`/`crv` on legacy rows AND expires non-target keys before the new code boots:

```sql
-- 1. Backfill legacy rows so getLatestKeyByAlg() and /jwks never treat them as the new alg.
UPDATE "jwks"
SET
  "alg" = COALESCE(
    ("publicKey"::jsonb)->>'alg',
    CASE ("publicKey"::jsonb)->>'crv'
      WHEN 'Ed25519' THEN 'EdDSA'
      WHEN 'Ed448'   THEN 'EdDSA'
      WHEN 'P-256'   THEN 'ES256'
      WHEN 'P-521'   THEN 'ES512'
      ELSE CASE ("publicKey"::jsonb)->>'kty'
        WHEN 'RSA' THEN 'RS256'
        ELSE 'EdDSA'
      END
    END
  ),
  "crv" = COALESCE("crv", ("publicKey"::jsonb)->>'crv')
WHERE "alg" IS NULL;

-- 2. Expire old keys so resolveSigningKey() skips them and mints a key for the new alg.
--    Use IS DISTINCT FROM so any NULL row is never silently skipped.
UPDATE "jwks"
SET "expiresAt" = COALESCE("expiresAt", NOW())
WHERE "alg" IS DISTINCT FROM 'ML-DSA-65';
```

Configure `gracePeriod` to match your access-token lifetime (for example `3600` seconds) so retired public keys remain in `/jwks` only while in-flight tokens drain, and pin accepted algorithms on the resource server (`jwtVerify(token, JWKS, { algorithms: ["ML-DSA-65"] })`) so retired keys cannot downgrade verification:

```ts
jwt({
  disableSettingJwtHeader: true,
  jwks: {
    keyPairConfig: { alg: "ML-DSA-65" as unknown as "EdDSA" },
    gracePeriod: 3600,
  },
});
```

## NOTES
- On `better-auth` 1.7.x with `jose` 6.2+ on Node 26 / OpenSSL 3.5+, `ML-DSA-65` works at runtime through `jose` even though `better-auth`'s TypeScript `JWKOptions["alg"]` union lists only classical algorithms; isolate the single cast and cover key generation, JWKS shape (`kty: "AKP"`, no `crv: null`), OIDC discovery, and strict `jwtVerify` in an integration test.
- Related: [Rotating BETTER_AUTH_SECRET makes the jwt() plugin's JWKS private key undecryptable](rotating-secret-breaks-jwks-private-key.md) (same `expiresAt = NOW()` rotation mechanism, triggered by secret rotation rather than algorithm migration).
- Related: [A negated comparison drops NULL rows into neither the set nor its complement](../postgres/negated-comparison-drops-null-rows.md) (why step 2 uses `IS DISTINCT FROM` instead of `!=`).
