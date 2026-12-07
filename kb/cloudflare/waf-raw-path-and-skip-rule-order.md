---
tech: cloudflare
tags: [waf, custom-rules, url-normalization, raw-fields, skip-action, rule-order, open-redirect]
severity: high
---
# A WAF rule on `//` paths never matches under URL normalization, and never runs after a skip rule

## PROBLEM
Two separate traps make a new WAF custom rule do nothing, with no error:

1. **URL normalization.** With the zone's URL normalization set to scope `incoming`, type
   `cloudflare` (the default), Cloudflare merges repeated slashes before rules are evaluated.
   `http.request.uri.path` for `///https://evil.example//` is `/https:/evil.example/`, so a rule
   testing `starts_with(http.request.uri.path, "//")` never matches. The origin still gets the
   original path, so an origin bug triggered by `//` (for example a trailing-slash redirect that
   returns `Location: //evil.example`, an open redirect) stays reachable through the proxy.
2. **Rule order after a `skip`.** A custom rule with `action: skip` and
   `action_parameters.ruleset: "current"` (a common "scanner bypass" or "partner bypass") skips
   every later rule in the custom ruleset for the traffic it matches. A block rule added at the
   bottom never applies to that traffic, so the scanner keeps reporting the finding even though
   other visitors are blocked.

## WRONG
```text
# appended after the existing bypass rule
1. skip  ruleset=current  when any(http.request.headers["x-scan"][*] eq "<token>")
2. block when http.host eq "www.example.com" and starts_with(http.request.uri.path, "//")
```

## RIGHT
```text
# placed first, and matching the unnormalized path
1. block when http.host eq "www.example.com" and starts_with(raw.http.request.uri.path, "//")
2. skip  ruleset=current  when any(http.request.headers["x-scan"][*] eq "<token>")
```
```bash
# check normalization, then validate without saving
cf url-normalization get -z example.com      # {"scope":"incoming","type":"cloudflare"}
cf rulesets rules create <ruleset-id> -z example.com --validate-only --body '{
  "expression":"(http.host eq \"www.example.com\" and starts_with(raw.http.request.uri.path, \"//\"))",
  "action":"block","position":{"before":"<skip-rule-id>"}}'
curl -s -o /dev/null -w '%{http_code}\n' --path-as-is 'https://www.example.com///https://evil.example//'   # 403
```

## NOTES
- Use `--path-as-is` with curl, or curl itself may rewrite the path before sending.
- `--validate-only` returns no output on success. Prove it works by sending a bad field name and
  checking the parser rejects it, and confirm the ruleset version did not change.
- The edge rule mitigates; fix the origin too, and test the origin directly (`--resolve host:443:<origin-ip>`),
  since the WAF hides it.
- Related: [Proxying a DNS-only record activates every Cloudflare-layer feature](dns-only-to-proxied-activates-features.md).
