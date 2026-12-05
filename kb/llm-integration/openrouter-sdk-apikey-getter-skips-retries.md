---
tech: llm-integration
tags: [openrouter, sdk, retries, token-exchange, workload-identity, oauth]
severity: high
---
# An `apiKey` getter in @openrouter/sdk runs outside the SDK's retries, so a token exchange needs its own

## PROBLEM
`@openrouter/sdk` accepts `apiKey: () => Promise<string>` and resolves it on every request, which is the natural hook for short-lived tokens (workload identity federation). The getter runs while security is resolved, before the SDK's retry loop, so a transient failure inside it (network error, timeout, 429, 5xx from the token endpoint) fails the request immediately with no retry. Concurrent requests near expiry each start their own exchange. OpenRouter WIF access tokens last at most 900 s, never outlive the subject JWT and have no refresh token, so every 15 minutes every in-flight request depends on that exchange. `invalid_grant` is deliberately generic and must not be retried.

## WRONG
```ts
const client = new OpenRouter({
  apiKey: async () => (await exchange()).access_token, // one blip = failed chat call
});
```

## RIGHT
```ts
let cached: { token: string; expiresAt: number } | null = null;
let inflight: Promise<string> | null = null;

async function getToken(): Promise<string> {
  const left = cached ? cached.expiresAt - Date.now() : 0;
  if (cached && left > 60_000) return cached.token;
  inflight ??= exchangeWithRetry() // 3 tries; retry network/timeout/429 (Retry-After, capped)/5xx only
    .then((t) => { cached = t; return t.token; })
    .finally(() => { inflight = null; });
  if (cached && left > 10_000) { inflight.catch(() => {}); return cached.token; } // serve stale while refreshing
  return inflight;
}
const client = new OpenRouter({ apiKey: getToken });
// On a 401 from the API, drop `cached` so the next call exchanges again.
```

## NOTES
Seen with @openrouter/sdk 1.5.x. Mint a fresh subject JWT for every exchange attempt.
