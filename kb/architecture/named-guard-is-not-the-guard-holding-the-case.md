---
tech: architecture
tags: [guard, safety-gate, control-flow, mutation-testing, triage, dead-code, attribution]
severity: high
---
# The guard a bug report names is often not the guard holding the case

## PROBLEM
A report arrives with a correct reading of a safety gate: this gate passes `isExtra: false` for a
record-less slot, so a name-based lookup could authorise a replacement that repoints the slot.
The predicate really does compute the wrong value, the hazard it describes is real in the
abstract, and the fix is one conjunct.

The case never reaches that gate. An earlier step in the same function had already reclassified
the input into a verdict the gate does not test (`"upgraded"`, where the gate opens with
`action === "replaced"`), and a different guard further downstream -- keyed on a stable id rather
than a name -- was carrying the case the whole time.

Two costs, and the second is the expensive one:

1. You ship a change to a safety-critical path that cannot alter any outcome, and record that you
   closed a hole.
2. The guard that is actually protecting production stays unnamed and untested. The next refactor
   weakens or deletes it with every suite green, and *then* the hazard is live -- now with a
   closed ticket saying it was handled.

The report was not wrong about the predicate. It was wrong about the control flow, and no amount
of re-reading the predicate reveals that. Reading tells you whether a value is wrong; only
execution tells you whether that value is ever consulted.

## WRONG
```js
// Read the gate, see the bug, patch the conjunct, add a test, ship.
if (
  action === "replaced" &&
  changesIdentity(slot, fresh.oracleId) &&
  !isNameCorrection({
    intended, attached, fresh,
    // Reads false whenever the record is absent -- i.e. exactly the shape
    // whose name proves least. Obviously wrong. Fix it.
    isExtra: !!slot.record && isExtraLike(slot),
  })
) {
  action = "suspect";
}

// The accompanying test asserts the slot was not overwritten. It passes.
// It also passed BEFORE the fix, and nobody checks that, because a green
// test looks like a working test.
```

## RIGHT
```js
// 1. Drive the REAL entry point over the suspect shape and observe which branch
//    and which guard decided it. Do not infer it from the predicate.
const { verdict } = await runTheRealJob(slotWithNoRecord, lookupAnswers("Soldier"));
// => "refresh-failed", set by the DOWNSTREAM id-keyed hold in the apply stage.
//    The gate in the report was never consulted: the verdict was not "replaced".

// 2. Mutation-test each candidate guard ONE AT A TIME over the same input table,
//    and write down which inputs each one actually carries.
//      disable the downstream id-keyed hold -> 11 of 14 inputs now write. It owns those.
//      disable the gate from the report      ->  3 of 14 inputs now write. It owns those.
//    A guard whose removal fails nothing is not holding anything.

// 3. Pin the ATTRIBUTION, not just the outcome. Each row names the guard that must
//    fire, so an input silently re-routing to the other guard is a red test rather
//    than a quiet change of which code is load-bearing.
const ROWS = [
  ["Soldier",           "Soldier",            "refresh-failed"], // id-keyed hold
  ["Soldier",           "Goblin // Soldier",  "suspect"],        // name gate
  ["Goblin // Soldier", "Soldier",            "suspect"],        // name gate
];
```

## NOTES
- The tell that you are in this situation: the proposed fix is behaviourally identical. Diff the
  outcomes over adversarial inputs with and without it. All identical means the predicate is dead
  for that gate, which is a control-flow fact and the thing to go find.
- Dead-but-correct-looking conjuncts are usually load-bearing *somewhere else*: here the gate was
  safe only because of a reclassification 110 lines above it, in a different function. That is a
  real coupling and worth removing on design grounds -- but it is a decoupling, not a bug fix, and
  saying which one it is keeps the next reader honest.
- When a guard is unreachable because an upstream step reclassifies the input, the upstream step
  is now part of the safety argument. Say so in a comment at the gate, naming the specific branch
  it depends on, or the next person deletes that branch and reopens the case.
- Same family as `precondition-gate-counts-unfiltered-collection.md` (the gate's input is not what
  the consumer sees) and `claude-code/guard-exclusion-on-absolute-path-vacuous-in-worktree.md` (a
  guard that passes while inspecting nothing). All three are "the check ran, on the wrong thing".
- See also `prove-a-hazard-is-reachable-before-fixing-it.md`, which covers the prior question of
  whether the state can occur at all.
