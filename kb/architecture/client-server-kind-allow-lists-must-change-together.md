---
tech: architecture
tags: [allow-list, client-server, validation, preferences, round-trip, silent-failure]
severity: medium
---
# A new kind added only to the client's allow-list 400s every save, and the server drops it on read

## PROBLEM
A preferences feature kept an allow-list of filter kinds in two places: the client (which kinds to render and send) and the server (which kinds an update may carry, and which kinds it returns on read). A new kind was added to the client only. Every save that included it failed with `400 Unknown update kind`, and the read path silently filtered the unknown kind out, so the UI fell back to its default each reload. Client unit tests passed because they never crossed the wire.

## WRONG
```ts
// client
export const FILTER_KINDS = ['status', 'priority', 'channel'] as const   // 'channel' is new
// server (unchanged)
const KNOWN = new Set(['status', 'priority'])
if (!KNOWN.has(update.kind)) return res.status(400).json({ error: 'Unknown update kind' })
```

## RIGHT
```ts
// One shared definition both sides import (a contracts package), or at minimum
// change both lists in the same commit, and test the full round-trip:
await api.savePreference({ kind: 'channel', mode: 'hide' })
expect((await api.getPreferences()).channel).toBe('hide')
```

## NOTES
- The read-side drop is the quieter half: nothing errors, the choice just never sticks.
- Related: [A client that derives an id the server's validator refuses fails every request for that input, silently](client-must-mirror-server-id-validator.md).
