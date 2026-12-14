---
tech: oauth
tags: [oauth, cimd, kill-switch, feature-flag, client-metadata, mcp]
severity: high
---
# A kill switch that only removes the metadata advertisement leaves the feature running

## PROBLEM
An env switch such as `MCP_CIMD=off` was wired only into the authorization server metadata:
it dropped `client_id_metadata_document_supported`, so well-behaved clients stop offering the
feature. The client store still recognised `https://` client IDs and resolved them from its
cache or by fetching the document. Any client that sent one anyway, and every client with a
cached row, kept working. "Off" killed nothing, which is exactly when you need it to: a fetch
or parsing problem the switch exists to contain.

Tests passed because they asserted the metadata changed, not that resolution stopped.

## WRONG
```ts
// metadata.ts
if (isCimdEnabled()) metadata.client_id_metadata_document_supported = true;

// clients-store.ts
if (isCimdClientId(clientId)) {
  return resolveCimdClient(dbPool, clientId); // still runs with MCP_CIMD=off
}
```

## RIGHT
```ts
// clients-store.ts: the switch gates the behaviour, not just the advertisement
if (isCimdClientId(clientId) && isCimdEnabled()) {
  return resolveCimdClient(dbPool, clientId);
}
```
```ts
it('stops resolving CIMD clients, fetched or cached, while MCP_CIMD=off', async () => {
  process.env.MCP_CIMD = 'off';
  const { provider } = harness({ cimdCache: [{ clientId: URL, clientData: DOC, expiresAt: future }] });
  await expect(provider.clientsStore.getClient(URL)).resolves.toBeUndefined();     // cached
  await expect(provider.clientsStore.getClient(OTHER)).resolves.toBeUndefined();   // fresh
  expect(fetchMock).not.toHaveBeenCalled();
});
```

## NOTES
- For every kill switch, list each code path the feature runs through (advertisement,
  resolution, cache read, background refresh) and test each one with the switch off.
- Tokens already issued can stay valid until expiry; that is a choice to state, not an accident.
