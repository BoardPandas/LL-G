---
tech: better-auth
tags: [better-auth, oauth-provider, jwt, jwks, cloudflare-workers, ml-dsa, post-quantum]
severity: high
---
# jwt.sign requires remoteUrl, which makes oauthProvider self-fetch JWKS over HTTP

## PROBLEM
When implementing custom JWT signing with Better Auth's `jwt()` plugin and `@better-auth/oauth-provider` (for example, signing OAuth 2.1 `typ: "at+jwt"` access tokens with post-quantum `ML-DSA-65` while keeping OIDC `id_token`s on `ES256` because `@better-auth/oauth-provider` 1.7.x hardcodes `JWS_ALGORITHMS = ["EdDSA", "ES256", "ES512", "PS256", "RS256"]` and rejects `ML-DSA-*` on per-resource `signingAlgorithm`), `jwt()` enforces two interacting behaviors that break self-hosted JWKS endpoints:

1. **Constructor guard forces `remoteUrl`:** `jwt()` throws `options.jwks.remoteUrl must be set when using options.jwt.sign` (`plugins/jwt/index.mjs`), and when `remoteUrl` is set, Better Auth's built-in `/jwks` endpoint throws `NOT_FOUND`.
2. **`oauthProvider` switches from in-process JWKS reads to outbound HTTP:** `@better-auth/oauth-provider`'s `getJwksSource()` checks `jwtPlugin.options?.jwks?.remoteUrl`. When `remoteUrl` is present, `/oauth2/userinfo`, `/oauth2/introspect`, and logout-token verification fetch `remoteUrl` over HTTP instead of calling `jwtPlugin.endpoints.getJwks` in-process. If `remoteUrl` points back at the same authorization server (e.g. `https://auth.example.com/api/auth/jwks`), Cloudflare Workers fails the self-fetch (Error 1042 / 522), and Vitest / Miniflare suites unexpectedly attempt a live internet request.

The trap is silent during token issuance: `/oauth2/authorize`, `/oauth2/token`, and an external resource server verifying against `/api/auth/jwks` all pass, while `/oauth2/userinfo` and `/oauth2/introspect` fail at runtime.

## WRONG
```ts
import { jwt } from "better-auth/plugins/jwt";

// Satisfies the constructor check, but causes oauthProvider's getJwksSource()
// to HTTP-fetch https://auth.example.com/api/auth/jwks from inside the same
// Worker on /oauth2/userinfo and /oauth2/introspect, and disables /jwks.
jwt({
  jwks: {
    keyPairConfig: { alg: "ES256" },
    remoteUrl: "https://auth.example.com/api/auth/jwks",
  },
  jwt: {
    sign: async (payload, header) => signCustomJwt(payload, header),
  },
});
```

## RIGHT
Construct the base `jwt()` plugin with `remoteUrl` so constructor validation passes and `jwt.sign` stays wired, then clear `remoteUrl` on the returned plugin's `options.jwks` and supply an in-process `endpoints.getJwks` handler:

```ts
import type { BetterAuthPlugin } from "better-auth";
import { createAuthEndpoint } from "better-auth/api";
import { jwt } from "better-auth/plugins/jwt";

export function dualAlgJwtPlugin(env: Env): BetterAuthPlugin {
  const base = jwt({
    jwks: {
      keyPairConfig: { alg: "ES256" },
      // Satisfies jwt()'s constructor check for jwt.sign; cleared below so
      // oauthProvider reads endpoints.getJwks in-process (no HTTP self-fetch).
      remoteUrl: "https://auth.example.com/api/auth/jwks",
    },
    jwt: {
      sign: async (payload, header) => {
        const alg = header?.typ === "at+jwt" ? "ML-DSA-65" : "ES256";
        return signCompactJwt(env, alg, payload, header);
      },
    },
  });

  const getJwks = createAuthEndpoint("/jwks", { method: "GET" }, async (ctx) => {
    return ctx.json(await getPublicJwks(env));
  });

  return {
    ...base,
    options: {
      ...base.options,
      jwks: { keyPairConfig: { alg: "ES256" } },
    },
    endpoints: {
      ...base.endpoints,
      getJwks,
    },
  } as unknown as BetterAuthPlugin;
}
```

## NOTES
- OIDC discovery (`/.well-known/openid-configuration` and `/.well-known/oauth-authorization-server`) still advertises `${baseURL}/jwks` and `id_token_signing_alg_values_supported: ["ES256"]`, keeping third-party OIDC clients working while resource servers pin `algorithms: ["ML-DSA-65"]` for access tokens.
- On Cloudflare Workers, `ML-DSA-65` (`kty: "AKP"`) requires `compatibility_flags: ["webcrypto_modern_algorithms"]` on both the signing and verifying Workers. When exporting public `AKP` JWKs for `jose` 6.2+, include `alg: "ML-DSA-65"`, `kid`, `use: "sig"`, and omit `crv`, `ext`, and `key_ops`.
- Always exercise `/oauth2/userinfo` in integration tests against the minted access token — token issuance alone does not hit `getJwksSource()`.
- Related: [Changing jwt() keyPairConfig.alg on an existing DB crashes signing or silently keeps the old algorithm](jwt-keypair-alg-change-breaks-or-ignores-existing-jwks.md) (switching the single global `keyPairConfig.alg` instead of dual-algorithm routing).
