---
tech: mcp
tags: [mcp, hub, multi-execute, truncation, structuredcontent, images, screenshots, oneleet, pagination, monitors]
severity: high
---
# Hub MULTI_EXECUTE_TOOL truncates results over 100 KB: check `truncated`, not just the text

## PROBLEM
The MCP Hub's `MULTI_EXECUTE_TOOL` cuts any single tool result whose text side (text, `structuredContent`,
metadata) is over about 100 KB (`HUB_MAX_RESULT_BYTES`). The text ends in
`[Result truncated: kept 100000 of N bytes. ...]`, and a `structuredContent` larger than the cap is dropped.
The entry still says `ok: true`, because the tool itself succeeded. Since Hub 0.38.0 the entry also carries
`truncated: true` and a `truncation` object (`original_bytes`, `kept_bytes`, `text_truncated`,
`structured_content_dropped`, `media_omitted`, ...), so the cut is no longer silent, but a caller that reads
only `ok` and the rows still gets a list that looks complete while its later rows are gone.

List endpoints that embed large nested objects hit this fast. Oneleet's `TenantVendorList` returns each
vendor's full assessment template inline, so about 10 vendors exceed 100 KB. A count of "vendors found" from
the truncated text is wrong. Batching several tools into one call does not help: each result is cut on its own.

The underlying server may also refuse outright: Oneleet's `VendorList` (the shared catalog) returns
"larger than the 1048576 bytes a tool result can carry" with `isError: true`.

Images and audio are budgeted separately (`HUB_MAX_MEDIA_BYTES`, 750 KB per response by default, measured as
base64 as sent) and are never byte-cut. Hub 0.38.0 and later move each `image` / `audio` block out of the JSON into
its own content block after it, so the model sees a real image; the entry keeps a placeholder
`[Image (image/webp, N bytes base64): attachment 1 of this response, after the JSON.]`. Over the budget (counted
across the whole batch, in call order), past 20 blocks per response, or malformed, a block is replaced whole by
`[Image omitted: ..., N bytes base64, over the Hub's 750 KB limit ...]`, listed in `truncation.media_omitted`
(first five, each with `base64_bytes`) and counted in `truncation.media_omitted_count`.

Every media size the Hub states is the base64 length, about 4/3 of the decoded size a tool reports in its own
JSON (ChromeMCP's `"bytes":72374` arrives beside the Hub's `96500 bytes base64` for the same screenshot). Compare
like with like: decoded = base64 x 3/4, minus padding. Hub 0.38.0 printed the same number without the `base64`
label and named the field `bytes`; 0.38.1 renamed it `base64_bytes`. Before 0.38.0, a screenshot sent as base64 text was
byte-cut and unusable, and an `image` block was dropped silently whenever the result went over 100 KB.

## WRONG
```js
// One list call, then trust whatever rows came back
const r = (await hub.multiExecute([{ tool_slug: "oneleet__TenantVendorList", arguments: {} }])).results[0];
const rows = r.result.structuredContent?.rows ?? parseText(r.result.content); // structuredContent missing; text truncated
console.log(`${rows.length} vendors`); // undercount; `ok` is still true
```

## RIGHT
```js
const r = (await hub.multiExecute([{ tool_slug: "oneleet__TenantVendorList", arguments: {} }])).results[0];
const text = r.result.content.filter(c => c.type === "text").map(c => c.text).join("");
if (r.truncated || !r.result.structuredContent || /Result truncated/.test(text)) {
  // Treat the list as incomplete (r.truncation says what was removed). Take only ids from it
  // (newest-first rows survive), then read each item with a narrow per-item tool.
}
// Per item: TenantVendorGetAssessment / TenantVendorGet, a few per call.

// Screenshots: ask for a viewport shot at modest quality; if r.truncation?.media_omitted is set,
// retry smaller (lower quality, downscale, viewport instead of full page) rather than reading base64.
```

## NOTES
- Check `truncated` on the entry (0.38.0+). The text marker is still there for older Hubs and text-only clients.
- Results newest-first means a newly added row is still at the top of a truncated list, so the id of a vendor
  you just created can be read from it; the totals cannot.
- Recovering ids from the kept prefix: the cut text is not valid JSON, so `JSON.parse` fails. Split it into rows
  at each row start (`{"createdAt":` for `TenantVendorList`) and take the row-level `"id"` that comes just
  before `"isCompleted"`. The first UUID in a row is often a linked evidence id, because the `evidence` array
  comes first, not the tenant vendor id. Confirm each id with a per-item read (`TenantVendorGetAssessment`)
  before passing it to a write such as `EvidenceUpdateLinkToVendor`.
- Finding an older item that fell past the cut: newest-first means older rows are the ones lost, and a
  read-only agent reading only the kept prefix will wrongly report the vendor as "not tracked". Search a
  monitor whose asset type covers the items instead. For Oneleet vendors, the "All vendors are assessed"
  monitor (asset type `oneleetVendor_v1`) works: `MonitorAssetResultList` with its monitor id and
  `search: "<vendor name>"` returns one small row whose `assetInstanceId` ends in
  `oneleetVendors-<tenantVendorId>` and whose `linkUrl` contains `/vendors/<tenantVendorId>/`. Get the monitor
  id once from `MonitorList` (itself truncated, so search the kept text for the monitor name), then confirm
  the vendor id with `TenantVendorGet`. Its row counts also give the true vendor total.
- The durable fix is to keep each item id in your own records when you create or first read the item, so later
  work never needs the full list.
- Direct and promoted Hub tools (not via `MULTI_EXECUTE_TOOL`) carry the same report under
  `_meta["ai.boardpandas.hub/truncation"]`.
- Related: [hub-execute-command-times-out-after-about-60-100s.md](hub-execute-command-times-out-after-about-60-100s.md).
