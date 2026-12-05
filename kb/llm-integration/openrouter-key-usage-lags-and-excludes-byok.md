---
tech: llm-integration
tags: [openrouter, api-keys, usage, byok, cutover, monitoring]
severity: medium
---
# OpenRouter key `usage` lags and excludes BYOK; watch `limit_remaining` to see which key carries traffic

## PROBLEM
During a credential cutover (static key to a new key or a workload-identity key) you want proof that traffic moved. `GET https://openrouter.ai/api/v1/key` returns `usage`, `usage_daily` and `limit_remaining`. `usage` updates minutes late and never counts BYOK requests (models routed through your own provider key, e.g. Gemini on your own Vertex key). A key carrying real BYOK traffic can show `usage` near zero, so the old key looks idle too early and the new key looks unused.

## WRONG
```bash
# "usage hasn't moved on the old key, so it's safe to delete"
curl -s -H "Authorization: Bearer $OLD" https://openrouter.ai/api/v1/key | jq .data.usage
```

## RIGHT
```bash
# limit_remaining falls within about a minute and counts BYOK spend against the key limit
for k in OLD NEW; do
  curl -s -H "Authorization: Bearer ${!k}" https://openrouter.ai/api/v1/key \
    | jq -r --arg k "$k" '"\($k) limit_remaining=\(.data.limit_remaining)"'
done
# Sample twice, several minutes apart: the key whose limit_remaining keeps falling carries traffic.
```

## NOTES
Needs a credit limit on the key ("Credits and BYOK both count toward this limit"). `/api/v1/key` also accepts a workload-identity access token. Related: [OpenRouter WIF policies need workspace-owned keys](openrouter-wif-policy-needs-workspace-owned-key.md).
