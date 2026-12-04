---
tech: macos
tags: [sysadminctl, securetoken, filevault, volume-owner, apple-silicon, go, parsing]
severity: high
---
# sysadminctl -secureTokenStatus answers on stderr and names the user by full name

## PROBLEM
`sysadminctl -secureTokenStatus <shortname>` writes its answer to **stderr**, not
stdout, and the line names the account by its **full name**, not the short name you
passed:

```
2026-12-04 10:12:31.123 sysadminctl[4821:61234] Secure token is DISABLED for user Example Admin
```

A parser that reads stdout gets an empty string. A parser that matches
`for user <shortname>` never matches. Either way the result is "unknown" with no
error, so the agent quietly reports that it can't tell whether the account is a
volume owner. On Apple silicon that is exactly what decides whether the account can
authorize an update that needs a restart.

## WRONG
```go
out, err := exec.CommandContext(ctx, "/usr/sbin/sysadminctl", "-secureTokenStatus", name).Output() // stdout only: empty
if err != nil {
	return nil
}
re := regexp.MustCompile(`Secure token is (ENABLED|DISABLED) for user ` + regexp.QuoteMeta(name)) // short name never appears
```

## RIGHT
```go
out, err := exec.CommandContext(ctx, "/usr/sbin/sysadminctl", "-secureTokenStatus", name).CombinedOutput()
if err != nil {
	return nil
}
// Match only the verdict; the name on the line is the account's full name.
re := regexp.MustCompile(`(?i)secure token is (ENABLED|DISABLED) for user`)
m := re.FindStringSubmatch(string(out))
if m == nil {
	return nil // unknown, not false
}
enabled := strings.EqualFold(m[1], "ENABLED")
return &enabled
```

## NOTES
- Keep "no match" as unknown (`nil`), separate from DISABLED. A volume-owner gate
  should treat unknown as "not yet", never as a refusal.
- Check against a live Mac before trusting a fixture. The full-name behaviour only
  showed up on a real `sysadminctl` run, after hand-written fixtures had passed.
- Passing the name in argv is safe only if it is validated first (for example
  `^[A-Za-z][A-Za-z0-9_-]{0,31}$`), so it can't be read as an option.
