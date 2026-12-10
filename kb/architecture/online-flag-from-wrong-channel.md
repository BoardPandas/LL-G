---
tech: architecture
tags: [presence, liveness, heartbeat, websocket, status, reachability, timeout]
severity: high
---
# An "online" flag from one channel is wrong once the action uses another

## PROBLEM
A service shows a device as online from its periodic HTTP heartbeat, but remote actions go
through a separate long-lived connection (a command WebSocket). While both shared one network
path they failed together, so heartbeat age was a fine proxy. Once they run on different
hosts, ports or DNS names they fail independently:

- Heartbeat failing, command socket up: the device shows offline while actions would work.
- Heartbeat arriving, command socket down: the device shows online, every action is sent into
  nothing, and the caller waits out the full timeout before blaming the device.

Nothing errors. The status is plausible in both cases, and the second one costs every caller
the whole wait.

## WRONG
```sql
-- "online" means the heartbeat is recent, whatever channel the action needs
SELECT CASE WHEN last_heartbeat > NOW() - INTERVAL '2 minutes'
            THEN 'online' ELSE 'offline' END AS status
FROM devices;
```
```ts
const sent = await pushCommand(device);   // false: no server holds the socket
const session = await waitForAgent(45_000); // ...and wait 45 s anyway
```

## RIGHT
```sql
-- online = the action can reach it: the action's channel is fresh, or it was never
-- recorded (older data) and the heartbeat decides. Null-safe so NOT (...) keeps NULL rows.
SELECT CASE WHEN (command_seen_at IS NOT NULL AND command_seen_at > NOW() - INTERVAL '2 minutes')
              OR (command_seen_at IS NULL AND last_heartbeat IS NOT NULL
                  AND last_heartbeat > NOW() - INTERVAL '2 minutes')
            THEN 'online' ELSE 'offline' END AS status,
       last_heartbeat, command_seen_at   -- expose both, and name the failing one
FROM devices;
```
```ts
const dispatch = await dispatchCommand(device);
if (!dispatch.delivered) return endSession(describeUndelivered(dispatch)); // no wait
```

## NOTES
- Record the action channel's liveness durably (stamp at connect and on the keepalive sweep)
  so lists can read it in SQL; never clear it on close, let it age out, because a reconnect
  on another node can land between the close and its write.
- When the live presence store (Redis etc.) cannot answer, fall back to the old heartbeat rule
  rather than marking everything offline.
- Keep the existing status values; add per-channel timestamps and a one-line detail beside them.
- Related: postgres `negated-comparison-drops-null-rows`, supportforge `agent-stale-command-socket`.
