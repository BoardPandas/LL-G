---
tech: cloudflare
tags: [cf-cli, dns, delete, non-interactive, force, silent-no-op, scripting]
severity: high
---
# `cf` CLI deletes nothing in a non-interactive shell without `--force`

## PROBLEM
The `cf` CLI asks for confirmation before destructive commands such as `cf dns records delete`. When stdin is not a TTY (a script, a loop, an agent's shell), it prints the prompt with a hint, "non-interactive; pass --force to confirm", and returns without deleting anything. Nothing about the result marks it as a failure. A loop over ten record ids looks like it ran and changed nothing; only listing the zone afterwards shows every record still present.

`--dry-run` prints the DELETE request normally, which makes the real run look equally safe.

## WRONG
```bash
for id in $IDS; do
  cf dns records delete -z "$ZONE" "$id"   # prompts, sees no TTY, skips
done
dig +short CNAME old.example.com          # dig lags anyway, so proves nothing
```

## RIGHT
```bash
for id in $IDS; do
  out=$(cf dns records delete -z "$ZONE" "$id" --force 2>&1)
  grep -q "\"id\":\"$id\"\|\"id\": \"$id\"" <<<"$out" || echo "NOT DELETED: $id: $out"
done
# Verify through the API listing, not dig
cf dns records list -z "$ZONE" | jq -r '.[].id' | grep -Fx -f <(printf '%s\n' $IDS) && echo "still present"
```

## NOTES
- Verify deletions with the API listing. The authoritative nameservers keep answering the old records for 10 to 30 seconds after a successful delete, so an immediate `dig` shows them even when the delete worked.
- The same applies to any CLI destructive subcommand that prompts: without a TTY it may skip quietly. Check each result for the affected id, not the exit code or the absence of an error.
