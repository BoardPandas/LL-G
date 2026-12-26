---
tech: architecture
tags: [validators, documentation, citations, allow-list, silent-green, retirement]
severity: high
---
# Removing a retired directory from a link-checker allow-list makes its dead links pass green

## PROBLEM
A documentation citation or link guard often narrows its scan to a regex allow-list of
known source roots (for example `CITATION_ROOTS = (?:src|packages|legacy_agent)`) so
ordinary prose words are not mistaken for file paths. When `legacy_agent/` is retired
and replaced by `new_agent/`, updating the allow-list in place from `legacy_agent` to
`new_agent` looks like clean maintenance.

The moment `legacy_agent` leaves the regex, every remaining reference to
`legacy_agent/...` in live docs stops matching the scanner. The guard reports `0 dead
citations` and CI stays green while thousands of dead links and stale present-tense
sections survive across dozens of documentation pages. Because the checker is trusted
as the dead-link gate, nobody notices until an independent full-link sweep runs.

## WRONG
```js
// Retiring legacy_agent/ by swapping it out of the scanner allow-list
const CITATION_ROOTS = '(?:src|packages|new_agent)';
const CITATION = new RegExp(`(?<![\\w/])${CITATION_ROOTS}/[^\\s)\\]]+\\.(?:ts|go|rs)\\b`, 'g');
// CI output: "0 dead source citations (floor 0)" -- while 3,000+ legacy_agent/ links remain
```

## RIGHT
```js
// Option 1: keep retired roots in the scanner so any surviving live reference fails
const ACTIVE_ROOTS = ['src', 'packages', 'new_agent'];
const RETIRED_ROOTS = ['legacy_agent']; // stays until grep confirms 0 live references
const CITATION_ROOTS = `(?:${[...ACTIVE_ROOTS, ...RETIRED_ROOTS].join('|')})`;

// Option 2 (stronger): parse every local Markdown link target [text](path#L1-L2)
// regardless of top-level directory, resolving doc-relative then repo-root,
// so deleted roots, workflows, and top-level docs can never slip past an allow-list.
```

## NOTES
- Before removing any prefix from a validator allow-list, grep all live docs for that
  prefix and require zero hits (outside explicitly archived folders or struck-through
  historical notes like `~~legacy_agent/old.go~~`).
- The same blind spot hits `#Lstart-Lend` line-range checks on roots omitted from the
  allow-list (such as `.github/workflows/` or root `README.md`): link-target parsing
  catches both missing files and out-of-bounds line anchors across the entire repo.
- Related: `kb/architecture/derived-signal-goes-constant.md`.
