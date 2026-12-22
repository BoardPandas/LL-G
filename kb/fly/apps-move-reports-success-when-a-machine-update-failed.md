---
tech: fly
tags: [fly-io, flyctl, apps-move, organizations, machines, private-network, 6pn, tokens]
severity: high
---
# `fly apps move` reports success when a Machine update failed

## PROBLEM
`fly apps move` first moves the app record to the new organization, then updates each Machine so it joins that organization's private network. flyctl 0.5.19 ignores the error from each Machine update (`mach.Update(...)` in `internal/command/apps/move.go` discards its return value). If one fails, the command still prints "successfully moved" and exits 0.

The app is then listed under the new organization while the Machine keeps its old config and its old private address. It cannot reach `.internal` names of the apps that did move. On a stopped or standby Machine nothing shows this until the day you start it.

The only hint in the output is a missing line: a good move prints "Machine <id> updated successfully!" between "Updating machine <id>" and "successfully moved".

## WRONG
```bash
for app in <app-web> <app-worker> <app-db>; do
  fly apps move "$app" --org <new-org> --yes || exit 1   # exit 0 proves nothing about the Machines
done
fly apps list   # shows the new org even for a Machine left behind
```

## RIGHT
```bash
fly apps move <app> --org <new-org> --yes

# Every Machine in the new org shares the same first three groups of private_ip
fly machines list -a <app> --json | jq -r '.[] | "\(.id) \(.state) \(.private_ip) \(.updated_at)"'

# A Machine still on the old prefix, or with an old updated_at: repeat the update
# with the image it already has. This also prints the error the move hid.
fly machine update <machine-id> -a <app> --image <same-image> --skip-start --yes
# (drop --skip-start for a Machine that should be running)
```

## NOTES
- Seen once in a four-app move: the Machine that failed runs an image stored in another app's registry repository, and that app had moved seconds earlier. The hidden error was never captured, so the cause is not confirmed. The repeated update worked about 20 seconds later.
- Stopped Machines stayed stopped through the move. A running Machine restarts; a small Postgres was down about 10 seconds.
- Machine ids, volumes, secrets, public and egress IPs and certificates were unchanged. Private addresses change, and default private networks are per organization, so move apps that talk to each other together.
- An org-scoped token for the old organization does not reach the moved app. Create one in the new organization and replace it in CI. The remote builder does not move either: the next remote build creates a new one with default size and an empty cache.
- Being a member of both organizations was enough; no admin role was needed.
