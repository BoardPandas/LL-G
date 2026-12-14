---
tech: react-native
tags: [expo, eas, eas-submit, android, google-play, mcp, workflows]
severity: medium
---
# The Expo MCP connector cannot submit an Android build when a Google service account key is configured

## PROBLEM
Submitting a finished Android build through the Expo MCP connector's `build_submit` tool
fails with a GraphQL error: `conflict between exclusive peers [googleServiceAccountKeyId,
googleServiceAccountKeyJson]`. The project's Play submission credentials are fine: the same
build submits from the CLI or an EAS workflow. The tool sends both fields, and the API
accepts only one. iOS submissions through the same tool work.

## WRONG
```text
build_submit({ platform: "android", buildId: "<build-id>", profile: "production" })
-> conflict between exclusive peers [googleServiceAccountKeyId, googleServiceAccountKeyJson]
```

## RIGHT
```yaml
# .eas/workflows/submit-android.yml on a throwaway branch, run once then deleted
name: Submit Android build
jobs:
  submit:
    type: submit
    params:
      build_id: <build-id>
      profile: production
```
Run it with the connector's `workflow_run` (or `eas workflow:run`), confirm success, then
delete the branch.

## NOTES
- The workflow uses the credentials stored on EAS, so no key leaves Expo.
- Re-test the connector tool after Expo updates it; the workaround may become unnecessary.
