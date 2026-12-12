---
tech: magic-tcg
tags: [magic-the-gathering, plus-one-counters, replacement-effects, ordering, arithmetic]
severity: medium
---
# Counter-modifier order is the controller's choice, so additive before multiplicative

## PROBLEM
When two or more effects modify how many +1/+1 counters would be put on a
creature, neither the game nor timestamp order decides which applies first. **The
affected object's controller chooses**, per the Branching Evolution ruling
(2020-06-23): *"If two or more effects attempt to modify how many counters would
be put onto a creature you control, you choose the order to apply those effects,
no matter who controls the sources of those effects."*

Two things go wrong, and both are quiet.

**The arithmetic.** Additive and multiplicative modifiers do not commute, so
getting the order wrong silently loses counters every single time a counter event
happens. With a base of 4, Hardened Scales (+1) and Branching Evolution (x2):

- additive first:        (4 + 1) x 2 = **10**
- multiplicative first:  (4 x 2) + 1 = **9**

One counter per event, forever. An analysis that reports 9 is wrong output with
nothing to flag it, because 9 is a perfectly plausible number.

**The assumption that there is no choice.** Many write-ups treat the order as
fixed by the order the enchantments were played, or state that it "does not
matter". Both are wrong, and the second one is why the arithmetic error survives
review.

This applies to enters-the-battlefield counters too, not only to counters added
later: the same card's second ruling is *"If a creature you control would enter
the battlefield with a number of +1/+1 counters on it, it enters with twice that
many instead"*, and CR 122.6 confirms that "counters put on an object" covers an
object given counters as it enters.

## WRONG
```text
Hardened Scales and Branching Evolution both out, creature enters with 4:
  4 x 2 = 8, then +1 = 9 counters.
(or)
  The order is set by which enchantment resolved first.
(or)
  Doesn't matter which order, you end up in the same place.
```

## RIGHT
```text
You choose the order each time counters would be put. Apply every ADDITIVE
modifier first, then every MULTIPLICATIVE one:

  base 4, Hardened Scales (+1), Branching Evolution (x2)
  -> (4 + 1) x 2 = 10

The choice is made per counter event, and it covers counters a creature enters
with as well as counters added on the battlefield (CR 122.6).

It also covers modifiers an OPPONENT controls: "no matter who controls the
sources of those effects" means you still pick the order for counters going on
your own creature.
```

## NOTES
Source: Branching Evolution rulings, 2020-06-23, plus CR 122.6. The same choice
rule governs any stack of these: Hardened Scales, Branching Evolution,
Corpsejack Menace, Kalonian Hydra's attack trigger, Benevolent Hydra's "that many
plus one", Vorinclex, and Innkeeper's Talent.

Marked medium rather than high deliberately. It does not corrupt the game state,
it leaves value on the table, and it only becomes wrong *output* when someone
states the resulting total. Load it whenever a deck or a line involves two or
more counter modifiers at once, which is the only place it bites.

Do not confuse this with the separate case where a replacement effect has nothing
to modify. At zero counters none of these apply, because each is worded "if one or
more +1/+1 counters would be put" -- see
[X is 0 off every cheat-into-play effect](x-is-zero-off-every-cheat-into-play-effect.md).
