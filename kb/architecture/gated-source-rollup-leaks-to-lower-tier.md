---
tech: architecture
tags: [authorization, access-tiers, llm, data-leak, rollup, derived-data]
severity: high
---
# A rollup computed from an access-gated source leaks it into any artifact readable at a lower tier

## PROBLEM
An AI-generated contact profile, readable by ordinary staff, included a short engagement/sentiment label. The label was a rollup over several sources, one of which (CRM email threads) was visible only to a higher role. Even reduced to a 3-value label, the profile let lower-tier readers infer the content of mail they were not allowed to open (e.g. the label flipped to "negative" right after a sales exchange). Each source's own access check passed; the leak was in the aggregation feeding a lower-tier artifact.

## WRONG
```ts
const signals = [...await ticketMessages(contact), ...await crmEmails(contact)]  // crmEmails: higher role only
profile.sentiment = summarize(signals)   // profile is readable by every staff member
```

## RIGHT
```ts
// Compute a measurement only from sources every reader of the artifact may see.
const signals = await ticketMessages(contact)
profile.sentiment = summarize(signals)
// If the gated signal matters, put it in a separate field/artifact gated at the higher tier.
```

## NOTES
- Treat a derived artifact's readable tier as the MIN over its readers, and its inputs as needing to be at or below that tier.
- Applies equally to LLM prompts that generate the artifact: whatever is in the prompt can surface in the output.
