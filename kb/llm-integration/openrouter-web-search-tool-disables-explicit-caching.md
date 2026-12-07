---
tech: llm-integration
tags: [openrouter, prompt-caching, cache-control, web-search, server-tools, cost]
severity: high
---
# OpenRouter's `openrouter:web_search` server tool turns off explicit prompt caching for the request

## PROBLEM
A request that marks its stable prefix with explicit `cache_control` breakpoints writes and reads the cache as expected when it carries ordinary function tools. Add the `openrouter:web_search` server tool to the same request and nothing is cached: `usage.prompt_tokens_details.cache_write_tokens` stays 0, and the first call of every conversation reads 0% from cache. Nothing errors and the answers are fine, so it shows up only as cost and latency.

## WRONG
```jsonc
{
  "model": "<model>",
  "messages": [
    { "role": "system", "content": [{ "type": "text", "text": "<long stable instructions>", "cache_control": { "type": "ephemeral" } }] },
    { "role": "user", "content": "..." }
  ],
  "tools": [
    { "type": "openrouter:web_search", "parameters": { "max_results": 5 } },
    { "type": "function", "function": { "name": "lookup", "parameters": { "type": "object" } } }
  ]
}
```

## RIGHT
```jsonc
// Keep web search off the turns whose prefix you need cached; offer it on a separate call
{
  "model": "<model>",
  "messages": [ /* same cache_control on the stable prefix */ ],
  "tools": [{ "type": "function", "function": { "name": "lookup", "parameters": { "type": "object" } } }]
}
```
Confirm caching from the response, not from the request you sent: `cache_write_tokens > 0` on the first call and `cached_tokens > 0` on the next.

## NOTES
- Function tools alone cache normally; the server tool is what disables it.
- Record `cached_tokens` and `cache_write_tokens` per call (the first call of a conversation is the one to watch), so a request-shape change like this is visible the day it ships.
- Related: [OpenRouter key `usage` lags and excludes BYOK](openrouter-key-usage-lags-and-excludes-byok.md).
