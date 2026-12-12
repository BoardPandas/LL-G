---
tech: magic-tcg
tags: [magic-the-gathering, x-spells, cascade, tutor, plus-one-counters, comprehensive-rules]
severity: high
---
# X is 0 off every cheat-into-play effect, and no counter doubler saves the 0/0

## PROBLEM
"Cheat a huge X creature into play for free" is one of the most reliable wrong
answers in deck analysis. X does not carry over, and two independent rules force
it to zero from different directions:

- **CR 107.3b** -- casting a spell with {X} in its mana cost while paying neither
  its mana cost nor an alternative cost that includes X means "the only legal
  choice for X is 0". This covers cascade, hideaway ("play without paying its
  mana cost") and every free-cast rider.
- **CR 107.3g** -- a card in any zone other than the stack has its {X} treated as
  0. This covers every tutor that *puts* a card onto the battlefield instead of
  casting it, and every "mana value N or less" check made in hand, library or
  graveyard.

So a `{X}{G}{G}` creature whose printed body is 0/0 arrives as a 0/0 and dies
immediately. **This fails as data, not as an error**: the cascade resolved, the
tutor found a legal card, the permanent entered, nothing reported a problem, and
the creature is in the graveyard.

Two further traps catch the people who already know the first part.

**The +1/+1 counter modifiers do not rescue it.** Hardened Scales, Branching
Evolution and Benevolent Hydra are all worded "if one or more +1/+1 counters
would be put...". At X=0 no counters would be put, so no replacement effect
applies at all, and twice zero is still zero. Neither does a graft land or any
other triggered counter-adder: **CR 704.3** performs state-based actions and
repeats the check *before* waiting triggered abilities are put on the stack, so
the 0/0 is already in the graveyard when the trigger would go on the stack.

**The "mana value N or less" gate is wide open because of the same rule.** Since
107.3g makes an X card's mana value 0 outside the stack, a `{X}{G}{G}` creature
in hand reads as mana value 2 and therefore *qualifies* for "cast a spell with
mana value 5 or less without paying its mana cost". The effect will happily
offer you the biggest creature in the deck and then kill it.

## WRONG
```text
Cascade off a 10-mana Hydra hits Primordial Hydra ({X}{G}{G}): free 0/0 that
then doubles its counters every upkeep -- great hit.

Rishkar's Expertise lets me free-cast a {X}{G}{G} Hydra for a big X, because
it only checks mana value 5 or less.

Even at X=0 it survives: Branching Evolution doubles the counters and
Hardened Scales adds one, so it enters as a 1/1 or 2/2.

Llanowar Reborn's graft moves a counter onto it as it enters, so it lives.
```

## RIGHT
```text
Every cheat-into-play effect delivers an X creature at X=0 (CR 107.3b for
"without paying its mana cost", CR 107.3g for "put onto the battlefield").

A base 0/0 X creature therefore dies on arrival. Only X creatures with a
NONZERO printed power/toughness survive, as that printed body:
  Voracious Hydra  0/1 -> lives as a 0/1, and its ETB "fight" mode still works
  Benevolent Hydra 1/1 -> lives as a 1/1 with its static and tap ability intact

Counter modifiers cannot help: "if one or more +1/+1 counters would be put"
never triggers on zero, and 2 x 0 = 0.

Graft and other triggered counter-adders cannot help either: CR 704.3 runs
state-based actions and repeats the check before waiting triggers reach the
stack, so the 0/0 is in the graveyard first.

Audit the deck the other way round: list the cheat-into-play effects, list the
X-cost creatures, and treat the overlap as the real whiff rate.
```

## NOTES
Ground every claim in CR 107.3b, 107.3g and 704.3. **CR 107.3m** is the related
rule that is easy to misapply as an out: it says an enters-the-battlefield
ability refers to the X chosen *for the spell*, but a permanent that was put onto
the battlefield was never a spell, so there is no spell X to inherit.

Quantify it rather than vetoing the cards. In a 99 with 10 X-cost creatures of
which 8 have a 0/0 body, and 63 legal cascade targets, that is about 13% per
cascade and about 42% that at least one of four cascades whiffs. That is a play
note with a sequencing fix (hard-cast the X creatures; aim the tutors at the
fixed-cost creatures), not a reason to cut either half.

The symmetry is worth remembering in the other direction too: the tutor's own X
is paid normally, so only the *fetched* card's X collapses. An `{X}{G}` tutor at
X=10 fetches a mana-value-10 creature at full size, provided that creature has
no {X} of its own.
