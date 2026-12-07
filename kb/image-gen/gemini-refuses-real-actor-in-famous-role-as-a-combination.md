---
tech: image-gen
tags: [gemini, content-filter, prohibited-content, real-person-likeness, reference-images, provider-fallback]
severity: high
---
# Gemini refuses a real actor in their famous role as a combination, so no single sentence or reference is the trigger

## PROBLEM
A Gemini image model returned `finishReason: PROHIBITED_CONTENT` on almost every request to paint a named real actor in the look of their best-known film role: about 1 pass in 45, and the passes did not reproduce. Bisecting the prompt found nothing. It was refused through the text alone, through reference photos with neutral text, with the character's name removed, and with each descriptive sentence removed in turn. Three rounds of prompt rewrites across nine images went nowhere.

What decided it was the person combined with the role's iconic look:
- The same actor's references with text for a different, non-iconic role in the same film passed.
- Deleting the one clause that described the role's costume in words let otherwise identical requests pass.
- Reference photos of that costume were refused once the scene was set in the role's fictional world, even with no costume text.
- Two characters from the same franchise in one scene were refused 7 of 7 times; each alone passed elsewhere.

## WRONG
```text
Round after round: remove the character's name, then one sentence, then another, then a reference,
re-rolling each time and reading every refusal as "the prompt is still wrong".
```

## RIGHT
```text
1. Treat a real person plus famous-role request as a refusal of the combination, not a bug in one sentence.
2. Decide whether the iconic look is needed. Describing the person without the role's costume, or setting
   the scene outside the role's fictional world, is what changed the outcome here.
```

## NOTES
- Measured with about 60 calls on one actor and role pair; read the specific triggers as an example of the pattern, not a rule for every pair.
- If your pipeline falls back to another provider on a content-filter refusal, check which provider painted a result before rewriting its prompt: a fallback that takes no reference images looks like a bad prompt.
- Related: [Innocent scene descriptions can trigger image safety filters](image-safety-composition.md), a refusal caused by composition rather than identity.
