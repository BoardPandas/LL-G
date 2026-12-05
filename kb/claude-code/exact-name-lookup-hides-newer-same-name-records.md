---
tech: claude-code
tags: [mcp, tool-use, lookup, data-freshness, verification]
severity: high
---
# A single exact-name lookup hides newer same-name records

## PROBLEM
A name-keyed lookup tool (an MCP `get_*_by_name`, a DB lookup, a catalog query) returns the
record literally named by your query and nothing else. When a newer or unreleased record shares
part of an older one's name, a single exact-name call returns only the old record, and you treat
that one hit as the whole truth. The data is not stale; the search is too narrow. The failure is
silent: the tool returns a valid record, so nothing signals that a better match exists, and you
answer the user confidently and wrongly.

Observed: a user referenced "Dack Fayden"; an exact-name `get_card("Dack Fayden")` returned only
the 2014 planeswalker, and the assistant told the user, twice, that the intended line could not
work. A 2026 card named "Dack Fayden, Helping Hand" existed in the same database and did exactly
what the user wanted. The database carried the new card; the exact-name call never looked for it.

## WRONG
```text
# Reference to "Dack Fayden" -> one exact-name call, treat the single hit as definitive
get_card("Dack Fayden")        # returns ONLY the card literally named that (2014 planeswalker)
# conclude: "that card can't do X"
# (wrong: "Dack Fayden, Helping Hand", a newer printing, exists and does X)
```

## RIGHT
```text
# Search the name FRAGMENT, enumerate every match, and check recent additions
search_cards("Dack Fayden")    # surfaces every record whose name contains the fragment
get_recent_sets()              # catches brand-new / unreleased printings
# If exactly one match comes back, say "this is the only match I found" instead of
# treating a single hit as the whole answer, so a miss is caught immediately.
```

## NOTES
Generalizes past MTG: any name-keyed tool (MCP `get_*_by_name`, a registry, a product catalog)
can hide sibling records and newer releases behind an exact-name hit. Surface all matches and
state the count. This is the printings/new-release twin of the card-identity hallucination trap
(a record you remember can have been reprinted or renamed since) applied to the tool's own
freshness rather than to memory.
