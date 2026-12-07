---
tech: claude-code
tags: [subagents, agent-tool, interruption, audit, external-writes, transcripts]
severity: high
---
# An Agent call reported as rejected may already have run, writes included

## PROBLEM
An `Agent` tool call can come back to the parent as "The user doesn't want to proceed with this tool use" after an interruption, even though the subagent ran to completion. The message describes what the parent saw, not what the subagent did. In one case a knowledge-base subagent had already pushed three commits to a shared GitHub repository, two of which overwrote index files with stale copies. The parent then told a peer session and the user that "this session made no writes", and the user had to correct it.

## WRONG
```text
Agent(...) -> "The user doesn't want to proceed with this tool use."
-> "Nothing was written; the subagent never ran."
```

## RIGHT
```bash
# Before claiming a session made no external writes, read what its subagents actually did
ls -t ~/.claude/projects/<project-slug>/<session-id>/subagents/agent-*.jsonl | head
grep -lE 'git push|gh api .*-X (PUT|POST|PATCH|DELETE)|gh api .*--method' \
  ~/.claude/projects/<project-slug>/<session-id>/subagents/agent-*.jsonl

# And check the remote itself
gh api "repos/<owner>/<repo>/commits?per_page=10" \
  --jq '.[] | "\(.sha[0:9]) \(.commit.message | split("\n")[0])"'
```

## NOTES
- Treat a rejected or interrupted Agent call as "unknown", not "did nothing", until the transcript or the remote says otherwise.
- If the subagent wrote to a shared repository, re-read every file it touched at the current head before building on it.
- Related: [Verifying a GitHub write via raw.githubusercontent reports a lost update that never happened](../git/raw-githubusercontent-stale-after-write.md).
