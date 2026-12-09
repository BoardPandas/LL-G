---
tech: graph-api
tags: [graph-api, signins, mcp, connector, select]
severity: medium
---
# Beta signIns queries over ~a week can overflow a connector's response-size cap

## PROBLEM

A beta `/auditLogs/signIns` query spanning roughly a week of activity can
exceed an MCP/connector's response-size cap (commonly around 100KB), causing
a silent truncation or a tool-level failure rather than a clear "too much
data" error. The failure mode reads like a bug in the connector or the query
itself, not a payload-size limit.

## WRONG

```http
GET /beta/auditLogs/signIns?$filter=createdDateTime ge 2026-01-01
# No $select -- every sign-in record comes back with its full set of nested
# properties (status, deviceDetail, location, authenticationDetails, etc.),
# and a week of activity blows past the connector's response cap.
```

## RIGHT

```http
GET /beta/auditLogs/signIns?$filter=createdDateTime ge 2026-01-01&$select=id,createdDateTime,userPrincipalName,ipAddress,clientAppUsed,status
# A $select of plain scalar fields (skip nested/complex properties) shrinks
# the payload enough to stay under the cap for the same date range.
```

## NOTES

This compounds with `signinactivity-needs-entra-p1.md` (licensing-gated 403)
and `mcp-permissionspass-still-enforced.md` (connector-level gating) -- all
three can look like "the query is broken" when the real constraint is
elsewhere (licensing, authorization, or payload size). Check which one
actually applies before assuming the query itself is wrong.
