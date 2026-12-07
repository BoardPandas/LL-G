---
tech: llm-integration
tags: [openrouter, spend, forensics, generation-id, management-key, analytics, leaked-key]
severity: medium
---
# Tracing unexplained OpenRouter spend: one generation id identifies the caller, and per-key history needs a management key

## PROBLEM
When an OpenRouter workspace shows spend nobody recognises (a model your apps do not use, "App: Unknown" in the Logs page), the regular inference key you already have cannot list keys, logs or activity, and it is easy to conclude the calls cannot be attributed. Two paths are easy to miss:

- **Any regular key in the workspace can read any generation by id**, other keys' included: `GET /api/v1/generation?id=<id>`. The answer carries `origin`, `user_agent`, `app_id`, `session_id` and `external_user`, so one generation id copied from the Logs page fingerprints the caller.
- **A management key** (created under Settings, Management keys) lists keys with `GET /api/v1/keys?include_disabled=true` (created, last used, disabled, usage) and answers `POST /api/v1/analytics/query` broken down by key and by dimensions such as `country`, `app`, `provider`, `finish_reason` and `session_id`.

In one incident a leaked key was driving thousands of agent calls from a country none of the workspace's own apps ran in; the `country` dimension was the tell.

## WRONG
```bash
# "Our key can't see logs, so we can't tell who made these calls"
curl -s -H "Authorization: Bearer $OPENROUTER_API_KEY" https://openrouter.ai/api/v1/key   # only this key's own totals
```

## RIGHT
```bash
# 1. Fingerprint the caller from one generation id (any key in the workspace)
curl -s -H "Authorization: Bearer $OPENROUTER_API_KEY" "https://openrouter.ai/api/v1/generation?id=<gen-id>" \
  | jq '.data | {model, origin, user_agent, app_id, session_id, external_user}'

# 2. With a management key: which key, from where, when
curl -s -H "Authorization: Bearer $MGMT_KEY" "https://openrouter.ai/api/v1/keys?include_disabled=true"
curl -s -X POST https://openrouter.ai/api/v1/analytics/query \
  -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" -d '{
    "metrics": ["<metric>"], "dimensions": ["country", "app"], "granularity": "hour",
    "filters": [{"field": "api_key_id", "operator": "eq", "value": "<64-char key hash>"}],
    "time_range": {"start": "2026-01-01T00:00:00Z", "end": "2026-01-02T00:00:00Z"}
  }' | jq '.data.data[]'
```

## NOTES
- Rows are at `.data.data[]`; with hourly granularity the time column is `date__hour`. Minute granularity allows only a 3-hour range.
- Clear your own apps first from your own per-call request log (model, tokens, cost, generation id), grouped by model.
- A disabled or deleted key answers `401 "User not found."`, which reads like an account problem.
- Run key-bearing commands under a secrets manager so the key never prints into a terminal or transcript.
- Related: [OpenRouter key `usage` lags and excludes BYOK](openrouter-key-usage-lags-and-excludes-byok.md).
