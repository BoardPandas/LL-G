---
tech: ninjaone
severity: high
tags: [ninjaone, oauth, refresh-token, expired-token, invalid-token, invalid-grant, reconnect]
---
# A dead NinjaOne refresh token returns expired_token then invalid_token, never invalid_grant

## PROBLEM

RFC 6749 says a refused refresh token comes back as `invalid_grant`, so code commonly treats only
that code as "the user must sign in again" and everything else as a transient failure to retry.
NinjaOne never sends `invalid_grant` for a dead refresh token. The first refusal is HTTP 400
`expired_token`; every later attempt is HTTP 400 `invalid_token`. Code keyed on `invalid_grant`
therefore leaves the connection in a retryable "failed" state forever: every user-context call
(such as `POST /device/{id}/script/run`) fails, and nothing tells anyone that a reconnect is the fix.

The refresh token also dies on a schedule. Observed: connected on day 0, a refresh after a 16-day
idle gap still worked, last good refresh on day 25, first `expired_token` on day 35. That fits a
fixed lifetime from sign-in of roughly 30 days, not an idle timeout. NinjaOne does not document it.

## WRONG

```ts
function isReconnectRequired(error: AxiosError): boolean {
  const code = (error.response?.data as { error?: string })?.error;
  return code === 'invalid_grant'; // NinjaOne never sends this: stays "failed" forever
}
```

## RIGHT

```ts
// Classify by status, not by error code.
function isReconnectRequired(error: AxiosError): boolean {
  const status = error.response?.status;
  if (status === undefined) return false;          // no answer: transient
  if (status === 408 || status === 429) return false; // timeout / rate limit: transient
  return status >= 400 && status < 500;            // any other 4xx: sign in again
}
```

Make "reconnect required" sticky (stop calling the token endpoint once it is set) and show it in
the UI with who connected the account and how to reconnect.

## NOTES

- Expect a reconnect about monthly; surface it before users hit it, or at least when they do.
- 5xx and network errors stay transient and retryable.
- Related: [oauth-authorization-code-flow.md](oauth-authorization-code-flow.md) for obtaining the
  refresh token in the first place (`offline_access` scope, `/ws/oauth/` paths).
