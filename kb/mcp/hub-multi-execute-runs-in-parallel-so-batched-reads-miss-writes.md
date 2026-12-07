---
tech: mcp
tags: [hub, multi-execute-tool, batching, parallelism, read-after-write, stale-reads]
severity: high
---
# Hub MULTI_EXECUTE_TOOL runs a batch in parallel, so a read batched with a write sees the state before the write

## PROBLEM
A hub-style `MULTI_EXECUTE_TOOL` call holding a write and a read of the same object (an `update_*` and an `analyze_*` or `get_*` on one record) runs both at once, not in list order. The read can finish against the old state and return a confident, well-formed answer about data that has already changed. Observed: an analysis batched with the update meant to change it reported the previous revision's numbers; its `rev` field was one behind the update's.

This happens even though each slug appears once, the case that [Hub MULTI_EXECUTE_TOOL batches of one slug return misattributed results](hub-multi-execute-same-slug-batch-misattributes-results.md) calls safe. Attribution is fine there; ordering is not.

## WRONG
```json
{"tools": [
  {"tool_slug": "vendor__update_draft",  "arguments": {"id": "d1", "ops": ["..."]}},
  {"tool_slug": "vendor__analyze_draft", "arguments": {"id": "d1"}}
]}
```

## RIGHT
```json
{"tools": [{"tool_slug": "vendor__update_draft", "arguments": {"id": "d1", "ops": ["..."]}}]}
```
```json
{"tools": [{"tool_slug": "vendor__analyze_draft", "arguments": {"id": "d1"}}]}
```
Send the read in a later call, once the write's result is back, and compare a revision or `updatedAt` field in the read with the one the write returned.

## NOTES
- Batch only calls that are independent of each other; anything that needs an earlier call's effect goes in a later call.
- Related: [Hub MULTI_EXECUTE_TOOL truncates results over 100 KB and drops structuredContent](hub-multi-execute-truncates-results-over-100kb-and-drops-structuredcontent.md).
