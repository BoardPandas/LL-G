---
tech: architecture
tags: [reachability, guard, safety-gate, triage, mutation-testing, no-op-change, invariants]
severity: high
---
# Prove a hazard is reachable before fixing it: enumerate the producers and diff the outcomes

## PROBLEM
A suspected hole in a safety check is almost always assessed by reading the check and the types
around it. That answers "is this value wrong?" It does not answer either of the two questions
that decide whether to change anything:

- **Can the state occur?** Does any write path actually produce the shape -- a record with field
  `A` set while field `B` is null? Reading the consumer cannot tell you. The constructor may start
  both null, every writer of `A` may read it out of a present `B`, and nothing may ever unset `B`.
- **Does the state reach the check?** Covered separately in
  `named-guard-is-not-the-guard-holding-the-case.md`.

Both failure directions are expensive. Fixing an unreachable case puts a change into a
safety-critical path for no benefit, and the confidence it manufactures ("we closed that") ends
the search for the real exposure. Declaring something unreachable from a grep alone is how a live
hole survives review, because a grep cannot see a dynamic delete, a schema default, or a
transport that fills one field and not its partner.

The trap is that a field *name* reads like a reachability claim. "A slot with an identity but no
record" sounds like a population. It is a shape, and whether anything mints it is a separate,
checkable fact.

## WRONG
```js
// `oracleId` is set and `scryfall` is null, so the conjunct below is wrong.
// The shape "looks possible" because the backfill writes the identity field.
// Patch the guard, write it up as a fix, move on.
isExtra: !!card.scryfall && isExtraLike(card.isExtra, card.scryfall),
```

## RIGHT
```bash
# CHECK A -- enumerate the producers. Can the shape be minted at all?
#   constructor:      oracleId: null, scryfall: null   -> fresh rows cannot have it
#   writers of oracleId: every one reads it out of a PRESENT record
#       syncIdentityFromRecord()  requires card.scryfall?.oracleId
#       adoptTokenRecord()        assigns the record and both ids together
#   anything that unsets the record afterwards?
grep -rn "scryfall = null\|delete .*\.scryfall\|\.scryfall = undefined" --include=*.ts src/
#   -> nothing. No path leaves the identity set with the record gone.
```

```js
// CHECK B -- diff the OUTCOMES over adversarial inputs, with and without the fix.
// Run the real path, not the predicate, and compare verdict-for-verdict.
//   14 name pairs chosen to straddle every branch (same name, front-face match,
//   front-face mismatch, case and whitespace variants, DFC both directions)
//   before the fix: refresh-failed x11, suspect x3
//   after  the fix: refresh-failed x11, suspect x3   <- identical, so it is a no-op
```

```
# Then say which check carried the conclusion, and what kind of change this now is.
# A verified no-op is no longer a correctness decision. Decide it on design grounds
# -- coupling, defence in depth, readability -- and record that it changed no behaviour.
```

## NOTES
- Run both checks. They are independent, and when they disagree, trust execution: the grep is a
  claim about the code you found, the run is a measurement of the code there is.
- A census of production data is a third, weaker check. It tells you the shape is absent *today*,
  which does not survive the next import. Use it as corroboration, never as the argument. And
  before claiming you cannot measure it, look twice for a read-only status or diagnostics endpoint
  that already reports it -- that capability is routinely missed because the obvious credential is
  missing from the current environment.
- "An empty field is not a pass." Record which of the checks you actually ran on the task's
  evidence line, because "no fix needed" and "not investigated" look the same a month later.
- Mutation-test in the direction that matters: reverting the *fix* should change nothing (proving
  the no-op), while disabling the *real* guard should go red (proving the test is not vacuous).
  A test that passes under both is testing neither.
