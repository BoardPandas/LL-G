---
tech: docker
tags: [secrets, env, docker-exec, docker-inspect, masking, allowlist, redaction]
severity: high
---
# Mask a container's environment by allowlisting the names you may print, not by denylisting secret-looking names

## PROBLEM
When you dump a running container's environment to check configuration, a filter that masks names containing `KEY|TOKEN|SECRET|PASSWORD` looks safe and is not. Credentials live under whatever names were chosen when they were set up: a vendor's API key was stored as `<VENDOR>_AI` (value shaped `<uuid>:<hex>`), matched none of the words, and was printed in full into a session transcript. It had to be rotated.

Line-based masking has a second hole. `env` prints a multi-line value (a PEM key, a JSON credential) across several lines, and a `sed` that rewrites `NAME=value` lines passes the continuation lines through untouched.

## WRONG
```bash
docker exec <container> env | sed -E '/(KEY|TOKEN|SECRET|PASSWORD)/s/=.*/=<masked>/'
# ACME_AI=1234abcd-...:deadbeef          <- printed in full
```

## RIGHT
```bash
# Print values only for names known to be safe; everything else shows as <set>.
# .Config.Env is a JSON array, so a multi-line value stays inside one element.
docker inspect --format '{{json .Config.Env}}' <container> | jq -r '
  .[] | index("=") as $i | .[:$i] as $k
  | if ($k | test("_(MODEL|SLUG|PROVIDER|EFFORT|REGION)$")) then . else "\($k)=<set>" end'
```

## NOTES
- `.Config.Env` holds what the image and the compose file set. A variable exported later by an entrypoint script is not in it; for that, read `/proc/<pid>/environ` (NUL-separated) of the process inside the container and apply the same allowlist.
- In an agent session the value lands in the transcript, which may be stored or shared, not only on your screen.
- Related: [A deploy detector that filters OUT the known-bad signature fires on any transient error](deploy-detector-denylist.md), the same denylist-versus-allowlist mistake in monitoring.
