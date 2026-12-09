---
tech: windows
tags: [windows, settings, microsoft-account, local-account]
severity: high
---
# Windows: can't remove a linked Microsoft account from a local account until auto-sign-in is toggled off first

## PROBLEM

In Windows Settings → Accounts → Email & accounts, a linked Microsoft/Hotmail
account on a local account shows only **Manage**, never **Remove** -- even
though removal is in fact possible. Without knowing the gate, the account
looks permanently stuck to the linked Microsoft account, leading to wasted
troubleshooting (re-logins, cache clears) or an unnecessary profile rebuild.

## WRONG

```text
Settings -> Accounts -> Email & accounts -> click the linked account
# Only "Manage" is offered. No "Remove" button appears, so it looks like the
# link cannot be broken short of deleting the whole local account.
```

## RIGHT

```text
Settings -> Accounts -> Your info
# Toggle OFF "Stop signing in to all Microsoft apps automatically"
# (i.e. disable automatic sign-in to Microsoft apps with this account)
Settings -> Accounts -> Email & accounts -> click the linked account
# "Remove" now appears alongside "Manage".
```

## NOTES

This is a Windows Settings UI gate, not a technical limitation of the
account link itself -- the account was always removable, the option was just
hidden until the auto-sign-in toggle was flipped.
