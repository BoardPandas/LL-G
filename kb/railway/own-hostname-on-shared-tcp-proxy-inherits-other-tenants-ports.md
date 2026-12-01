---
tech: railway
tags: [railway, tcp-proxy, dns, cname, attack-surface, security-scanner, false-positive, soc2]
severity: medium
---
# A hostname on your domain pointing at Railway's shared TCP proxy makes scanners report other tenants' databases as yours

## PROBLEM

A Railway TCP proxy endpoint looks like `maglev.proxy.rlwy.net:19037`. The hostname is not yours: the
`*.proxy.rlwy.net` hosts are shared by many Railway customers, and the **port** selects the service.
Every other customer whose TCP proxy landed on the same host is reachable there on its own port.

Give your proxy a friendly name on your own domain (`agent.example.com CNAME maglev.proxy.rlwy.net`,
DNS-only, because raw TCP cannot go through Cloudflare's HTTP proxy) and that name now answers on
**all** of those ports. An external attack-surface scanner that port-scans your domains then reports
"PostgreSQL Authentication - Detect" and "Redis Service - Detect" on `agent.example.com:<random port>`
as your exposed databases.

Why it is not obvious:

- The findings look real: the ports answer with genuine Postgres and Redis banners.
- Your own Postgres and Redis may be on Railway too, so "we left a public TCP proxy on the DB" is a
  believable explanation.
- Marking them false positive does not end it. Other customers keep opening ports, so each daily scan
  files new ones (22 ports across 9 days in one case). Some scanners have no host-level ignore rule or
  port scope for attack-surface findings, so each port must be closed out by hand.

## WRONG

```text
# Treat each finding as your exposure and start hunting for the DB proxy
agent.example.com:32782  PostgreSQL Authentication - Detect   -> "who exposed Postgres?"
agent.example.com:19842  Redis Service - Detect               -> "rotate Redis password?"

# ...or bulk-ignore the whole host, which also stops scanning your real port
ignore asset agent.example.com
```

## RIGHT

```text
1. Prove ownership per port. For every service in every project you own
   (Railway MCP list-tcp-proxies, or the dashboard's Networking tab):
     Postgres  -> no TCP proxies
     Redis     -> no TCP proxies
     API       -> maglev.proxy.rlwy.net:19037 -> app port 8443   <- your only port
2. Mark each finding on another port as a false positive, citing that check and the date.
3. Ask the scanner vendor to limit the host to your port, or to exclude service
   detection on its other ports. Keep scanning your own port.
4. Re-check after every scan; new ports will appear.
```

## NOTES

- Railway's TCP proxy docs say traffic to `domain:port` is proxied to your service and that Railway
  assigns the port. They do not say the domain is shared; the shared host is what you see when you
  check your own projects and find none of the reported ports.
- Ways to avoid it entirely, each with a cost: have clients connect to the Railway hostname directly
  (no name on your domain, so your scanner never sees it), or serve the TCP endpoint from a host with a
  dedicated IP.
- Do not ignore the whole hostname to silence the noise: that also hides findings on the one port that
  is yours.
- Related: `kb/railway/a-railway-pitr-restored-service-gets-a-public-tcp-proxy-and-a-read-write-archive.md`,
  a case where one of your own databases really does get a public TCP proxy, so check your services
  before calling a finding someone else's.
