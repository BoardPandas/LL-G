---
tech: llm-integration
tags: [openrouter, workload-identity, wif, api-keys, workspace, dashboard]
severity: medium
---
# OpenRouter WIF policies only act as workspace-owned keys, and New key defaults to a personal owner

## PROBLEM
An OpenRouter workload identity federation policy maps a token to an API key it "acts as". Only workspace-owned keys can be targeted. The Keys page's **New key** dialog defaults **Owner** to the signed-in person, so a key created for the policy is personal unless you change it. Nothing warns at creation: the key just never appears in the policy's **API key** picker, which lists workspace keys and management keys only. It looks like a caching or permissions problem, not an ownership one.

## WRONG
```text
Keys > New key
  Owner:  <your name>            (default, left as is)
  Name:   app-worker-wif
Workload identity > New policy > Acts as > API key
  -> app-worker-wif is missing from the list
```

## RIGHT
```text
Keys > New key
  Owner:  Workspace (No individual owner)
  Name:   app-worker-wif
  Expiration: No expiration     (an expiring target key silently ends every exchange)
Workload identity > New policy > Acts as > API key
  -> app-worker-wif (Default Workspace, sk-or-v1-...)
```

## NOTES
- The key's secret is never needed for WIF; dismiss the "Your new key" dialog without copying it.
- If you already created a personal key, delete it (owner cannot be changed) and recreate it owned by the workspace.
- Revocation: pausing the policy only stops new exchanges; issued access tokens live up to 15 minutes. Disabling the target key cuts access at once, since key state is checked on every request.
- Related: `railway/railway-issues-no-workload-oidc-tokens-so-wif-needs-your-own-issuer.md`.
