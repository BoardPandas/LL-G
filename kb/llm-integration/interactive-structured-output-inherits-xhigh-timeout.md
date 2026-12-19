---
tech: llm-integration
tags: [reasoning-effort, structured-outputs, timeouts, openrouter, gemini]
severity: high
---
# Interactive structured-output routes inherit xhigh reasoning and time out at 120s

## PROBLEM
When a shared LLM helper defaults to `xhigh` reasoning effort and the client wrapper defaults to a 120s wall-clock timeout, interactive structured-output routes look healthy on small smoke tests (finishing in ~20s) but silently stall past the 120s deadline on large real inputs and surface as HTTP 502 provider timeouts.

At `xhigh` effort, reasoning models spend most of their output budget thinking before emitting JSON:
- Measured on a Gemini API structured-output call: `xhigh` spent 93% of output on thinking and ran 88s to past 120s (21 of 27 runs missed the deadline), `high` ran 58s to 171s, `medium` ran 34s to 44s, and `low` ran 4s to 10s, with every result validated identically downstream.
- Measured on an OpenRouter interactive JSON extraction route over a ~100-item catalog: inheriting `xhigh` with a 120s default timed out 2/2 times as a 502, while setting explicit `medium` effort with a cacheable system prompt and 180s ceiling finished in 21s (HTTP 200).

Because small test prompts stay under 120s, the bug hides until production traffic sends a full-size payload, where it looks like a transient upstream outage instead of mis-scoped reasoning effort.

## WRONG
```ts
// Helper attaches default reasoning effort (for example, xhigh).
const creds = getUtilityLlm();

// Inherits xhigh reasoning, uncached system prompt, and 120s default timeout.
const reply = await callTextLlm({
  provider: creds.provider,
  apiKey: creds.apiKey,
  model: creds.model,
  system: SYSTEM_PROMPT,
  user: fullCatalogPrompt,
  responseSchema: ASSESS_SCHEMA,
});
```

## RIGHT
```ts
// Size below the reverse proxy ceiling (for example, 300s).
export const INTERACTIVE_ASSESS_TIMEOUT_MS = 180_000;

const creds = getUtilityLlm();

const reply = await callTextLlm({
  provider: creds.provider,
  apiKey: creds.apiKey,
  model: creds.model,
  // Explicitly scope reasoning effort for interactive extraction
  // (medium, or low when downstream checks verify every output).
  reasoning: { effort: resolveInteractiveEffort("chat") },
  system: [{ text: SYSTEM_PROMPT, cacheable: true }],
  user: fullCatalogPrompt,
  responseSchema: ASSESS_SCHEMA,
  timeoutMs: INTERACTIVE_ASSESS_TIMEOUT_MS,
});
```

## NOTES
- Pick the lowest reasoning effort that preserves schema and validation accuracy: use `low` when the call only reformats or extracts work checked deterministically afterwards, and `medium` for interactive compilation where light disambiguation still helps.
- Keep `timeoutMs` below the reverse proxy or gateway request timeout (for example, 180s under a 300s proxy ceiling) so the application returns a clear timeout error instead of a dropped connection.
- Test interactive structured-output routes with a full-size payload before shipping; a one-sentence smoke test will not catch an `xhigh` latency cliff.
- Related: [Reasoning models spiral silently in delta.reasoning](reasoning-model-spiral.md) and [AbortSignal.timeout() covers body streaming](../nodejs/abortsignal-timeout-covers-body-streaming.md).
