---
tech: cloudflare
tags: [zones, dns, account-move, compliance, oneleet, monitors, ignore, soc2, record-id]
severity: high
---
# Moving a zone to another account resets compliance-monitor ignores on its DNS records

## PROBLEM
Moving a domain to another Cloudflare account creates a new zone, and every DNS record in it
gets a **new record id**, even when the records are copied exactly (same type, name, content,
proxy status and TTL). Compliance platforms that collect Cloudflare DNS, such as Oneleet's
"Cloudflare DNS records have proxy enabled" monitor, key each asset on that record id
(`<connection>:cloudflareDNSRecord_v1:<record-id>`). After the move they drop the old assets
and add new ones:

- every DNS-only A/CNAME that was ignored with a written, approved reason (DKIM CNAMEs,
  `_acme-challenge` delegations, autodiscover/Intune, mail tracking and bounce hosts, raw-TCP
  proxies) starts **alerting** again, with a fresh SLA clock;
- the old ignore reasons are gone with the old assets, so they cannot be read back from the
  portal to re-apply;
- TXT and MX records are auto-ignored again and proxied hosts pass, so the zone looks partly
  healthy, which hides that the reviewed exceptions were lost.

Nothing in Cloudflare or the compliance tool links the move to the alerts. A careful move
(DNS diffed, rulesets copied) still triggers this.

## WRONG
```text
1. Move the zone and diff DNS and rulesets (see the related entry).
2. Treat the move as done.
3. A week later the monitor breaches its SLA on records that had approved exceptions.
```

## RIGHT
```text
Before the move:
  - Export the monitor's IGNORED assets for the zone with their reasons verbatim
    (asset name -> reason). The record id is the last segment of each asset instance id.
After the move (and after the tool re-collects Cloudflare):
  - List ALERTING assets; match each asset instance id's last segment to the new zone's
    record ids (GET /zones/{new}/dns_records) to confirm they are the moved records.
  - Re-ignore them per reason group with the saved text, plus a line such as
    "Re-applied <date> after the zone moved Cloudflare accounts (new record ids)".
  - Read back: the ignored count returns to its pre-move value.
Also re-check each saved reason: a record that changed target since it was reviewed
(e.g. a site that left a hosting platform) needs a new decision, not the old reason.
```

## NOTES
- Related: "Moving a domain to another Cloudflare account imports a lossy DNS scan and no
  rules" (moving-a-domain-between-accounts-imports-a-lossy-dns-scan-and-no-rules.md).
- In Oneleet, ignoring an already-ignored asset returns 204 but keeps the old reason; to change
  a reason, un-ignore then ignore again.
- Any tool that keys assets on Cloudflare record ids (CSPM, attack-surface inventories) is
  likely to behave the same way; check its suppressions after a zone move.
