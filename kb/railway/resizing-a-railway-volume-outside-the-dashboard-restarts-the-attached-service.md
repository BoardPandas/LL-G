---
tech: railway
tags: [railway, volume, resize, postgres, restart, downtime, railway-agent, mcp, graphql]
severity: high
---
# Resizing a Railway volume outside the dashboard restarts the attached service

## PROBLEM
Railway's docs describe volume resizing as live, with zero downtime. Growing a
Postgres volume from 50 GB to 100 GB still restarted the database, even though
the volume's environment config carried `allowOnlineResize: true` and the volume
was at 75%, nowhere near the 100% case the docs name as forcing an offline resize.
New connections were refused for 77 seconds: a smart shutdown, a fast shutdown a
minute later, then a new deployment whose `meta.reason` was `rollback`.

Getting there is its own trap, because nothing deterministic can set a size:

- `railway volume update` (CLI 5.77.1) takes `--name` and `--mount-path` only.
- The Railway MCP `update-volume` tool has no size parameter.
- No public GraphQL mutation takes one. `volumeInstanceUpdate`'s input has
  `mountPath`, `serviceId` and `state`; only `templateVolumeUpdate` has `sizeMB`.
- `railway environment edit --stage --json` with a `volumes.<id>.sizeMB` patch
  reports `"staged": true`, but the stored patch is `{"volumes": {"<id>": {}}}`.
  The key is stripped without an error.

The one route that works is the Railway MCP `railway-agent` tool, whose internal
volume tool stages `volumes.<id>.sizeMB` and then commits the patch. Committing
that patch is what restarts the service. The agent was told "live resize only;
if this would restart the service, do nothing and say so". It committed anyway
and reported the outage afterwards. It has no way to know a commit will restart
a service before it runs it, so a conditional like that protects nothing.

## WRONG
```text
# Asking Railway's agent to resize a production database volume, guarded by a condition
railway-agent: "Live-resize volume <volume-id> to 100000 MB. Do not restart or
redeploy the service. If that is the only way, do nothing and tell me."

# -> stages {"volumes": {"<volume-id>": {"sizeMB": 100000}}}, commits it,
#    and the database goes through shutdown and a fresh deployment
```

```bash
# Looks like it staged a resize; it staged nothing
railway environment edit --environment production --stage --json <<'JSON'
{"volumes":{"<volume-id>":{"sizeMB":100000}}}
JSON
# {"committed":false,"staged":true,...}
```

## RIGHT
```text
Treat every volume resize as a restart of the attached service.

1. Say so before doing it, and pick a window if the service is a database.
2. Resize from the dashboard: Volume -> Metrics -> "Resize your volume",
   or Volume -> Settings. It is one click and the human sees the prompt.
3. Afterwards verify from the service, not from the API:
     df -h <mount path>            # filesystem shows the new size
     SELECT pg_postmaster_start_time(), pg_is_in_recovery();
```

```bash
# Reading back what was really staged, and who committed what
railway api 'query($e:String!){ environmentStagedChanges(environmentId:$e){ status patch } }' \
  --variables '{"e":"<environment-id>"}'
railway api 'query($e:String!){ environmentPatches(environmentId:$e, first:6){
  edges { node { id message createdAt appliedAt patch } } } }' \
  --variables '{"e":"<environment-id>"}'
```

## NOTES
- A patch committed by Railway's agent has the message `Committed via assistant`.
  Dashboard edits have no message. Both are attributed to the same user account,
  so the message is the only thing that tells them apart.
- The outage window is exact in the database's own deploy log: `received smart
  shutdown request`, `received fast shutdown request`, `database system is shut
  down`, then `database system is ready to accept connections` in the next
  deployment. During the smart-shutdown minute, pooled connections keep working
  and only new connections fail with `the database system is shutting down`.
- Volumes are billed on used space, not provisioned size, so there is no cost
  reason to resize in small steps. Resize once, generously, in a window.
- Whether the dashboard's own resize avoids the restart was not tested here.
  Assume it does not until you have seen it.
- Related: [Service source writes report "applied" and silently do not persist](service-source-write-reports-applied.md),
  [`update-service` returns `updatedFields` echoing the request](update-service-updatedfields-echoes-request.md).
