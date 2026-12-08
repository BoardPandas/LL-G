---
tech: architecture
tags: [llm, derived-data, revision, fingerprint, race, conditional-write, dedupe]
severity: high
---
# A derived value stamped with the source revision read after a slow computation is stale forever

## PROBLEM
A worker computed a derived value (an LLM-judged sentiment for a conversation) and stored it with the source's revision/fingerprint so a dedupe pass could skip conversations whose revision already had a verdict. The revision was read at write time, after the model call, which could take up to 60 s. A message arriving during the call bumped the revision; the worker then wrote the verdict computed from the OLD input under the NEW revision. The dedupe worker saw "this revision is done" and never re-judged it. The stale value stayed until the next unrelated change.

## WRONG
```ts
const input = await loadConversation(id)
const verdict = await llm.judge(input)                 // up to 60 s
const rev = await currentRevision(id)                  // read AFTER the call
await db.query('INSERT INTO verdicts (conv_id, revision, value) VALUES ($1, $2, $3)', [id, rev, verdict])
```

## RIGHT
```sql
-- Capture the revision together with the input, before the call, and write only if it is still live.
INSERT INTO verdicts (conv_id, revision, value)
SELECT $1, $2::bigint, $3::text
WHERE (SELECT revision FROM conversations WHERE id = $1) = $2::bigint;
-- 0 rows inserted => input changed mid-call; leave it for the next pass.
```

## NOTES
- The general rule: a derived value's currency key must describe the input it was computed from, not the source's state at write time.
- A reused parameter in `INSERT ... SELECT` needs explicit casts (see the Postgres shelf).
- Related: [A derived cache's currency key must cover EVERY input, not just the obvious one](derived-cache-currency-misses-second-input.md).
