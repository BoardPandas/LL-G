---
tech: cloudflare
tags: [zones, dns, account-move, nameservers, rulesets, transform-rules, dnssec, pending-zone, workers, kv]
severity: high
---
# Moving a domain to another Cloudflare account imports a lossy DNS scan and no rules

## PROBLEM
Moving a zone between Cloudflare accounts by adding the domain to the new account creates a
**new** zone (new zone ID, status `pending`) whose DNS comes from an automatic scan, not from
the old zone. In a real move the scan:

- dropped records entirely: hosts that only exist as proxied CNAMEs, a DNS-only CNAME to a TCP
  proxy, inbound-mail MX/DKIM/SPF on a subdomain, platform verification TXT records
  (`_railway-verify.*`, `_fly-ownership.*`, `_acme-challenge.*` CNAMEs);
- imported each proxied CNAME (`api.example.com -> app.up.railway.app`) as proxied A/AAAA
  records pointing at Cloudflare's **own** anycast IPs (`104.21.x`, `172.67.x`), which cannot
  serve as an origin;
- turned DNS-only records proxied, including Microsoft 365 DKIM selector CNAMEs, autodiscover
  and Intune enrollment CNAMEs (a proxied DKIM CNAME breaks DKIM);
- copied **no rulesets**: the late Transform Rule that adds an origin-lock secret header and a
  WAF skip rule were missing, so with origin enforcement on every host would have returned 403;
- reset minimum TLS to 1.0.

Nothing warns about this, and the registrar nameserver change reached the registry within
about five minutes. While the new zone is still `pending`, its assigned nameservers already
answer, but they return proxied records **unproxied** (the raw CNAME target), so a resolver
that follows the new NS before activation goes straight to the origin and skips the proxy.

Account-level resources (Workers, KV namespaces, Turnstile widgets, account-owned API tokens)
never move with a zone, and Worker secrets cannot be read back.

## WRONG
```text
1. Add the domain in the new account and accept the scanned records.
2. Change nameservers at the registrar.
3. Wait for Cloudflare to activate the zone and assume config came along.
```

## RIGHT
```python
# Before the nameserver change: make the pending zone identical to the live one by API.
key = lambda r: (r["type"], r["name"], json.dumps(r.get("content")), json.dumps(r.get("data")), r.get("priority"))
old = {key(r): r for r in get(f"/zones/{OLD}/dns_records?per_page=500")}
new = {key(r): r for r in get(f"/zones/{NEW}/dns_records?per_page=500")}
for k, r in new.items():
    if k not in old: delete(f"/zones/{NEW}/dns_records/{r['id']}")   # e.g. A records to CF IPs
for k, r in old.items():
    if k not in new: post(f"/zones/{NEW}/dns_records", {f: r[f] for f in ("type","name","content","proxied","ttl","priority","data") if r.get(f) is not None})
    elif (new[k]["proxied"], new[k]["ttl"]) != (r["proxied"], r["ttl"]):
        patch(f"/zones/{NEW}/dns_records/{new[k]['id']}", {"proxied": r["proxied"], "ttl": r["ttl"]})

for phase in ("http_request_late_transform", "http_request_firewall_custom"):  # every phase the old zone uses
    rules = [{k: v for k, v in x.items() if k not in ("id","version","last_updated","ref")}
             for x in get(f"/zones/{OLD}/rulesets/phases/{phase}/entrypoint")["rules"]]
    put(f"/zones/{NEW}/rulesets/phases/{phase}/entrypoint", {"rules": rules})
    # compare for equality; never print secret header values
# Also diff /settings, bot_management, ssl/universal/settings, managed_headers, page rules.
# Re-run the diff until it reports 0 differences, then change nameservers
# (DNSSEC disabled and DS removed first), then:
put(f"/zones/{NEW}/activation_check")   # activated ~2 min later instead of waiting for the poll
```

## NOTES
- Disable DNSSEC on the old zone and confirm the registrar shows no DS records before the
  nameserver change; a stale DS against the new, unsigned zone makes validating resolvers
  SERVFAIL.
- Redeploy Workers into the new account from the secret store with
  `wrangler deploy --secrets-file <file>` so the first cron run already has its secrets, copy
  KV keys by API, and set `CLOUDFLARE_ACCOUNT_ID` on every wrangler call. A newly created
  account token can 403 on KV for a few seconds.
- A Turnstile widget keeps working from the old account; moving it means a new site key and
  secret in the site's code, so check its analytics before deleting it.
- Leave the old zone (status `moved`) for Cloudflare to expire: its nameservers keep answering
  for resolvers that cached the child NS set (TTL 86400).
- Related: [dns-only-to-proxied-activates-features](dns-only-to-proxied-activates-features.md),
  [proxying-does-not-move-open-connections](proxying-does-not-move-open-connections.md).
