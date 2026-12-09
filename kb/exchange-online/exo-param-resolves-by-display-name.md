---
tech: exchange-online
tags: [exchange-online, powershell, identity-resolution]
severity: high
---
# EXO cmdlet parameters like ForwardingAddress resolve by display Name, not a unique ID

## PROBLEM

Several Exchange Online cmdlet parameters that look like they accept an
identity (`-ForwardingAddress`, `-DeliverToMailboxAndForward` targets, and
similar recipient-lookup parameters) actually resolve against the mailbox's
display **Name**, not a stable identifier such as a GUID or primary SMTP
address. In a tenant with duplicate or near-duplicate display names -- common
after a merger, a re-hire, or an on-prem sync that appends a suffix to avoid a
collision (`bkennedy` vs `bkennedy_c994a1b2`) -- this resolves ambiguously, or
silently picks the wrong object, with no error on either side.

## WRONG

```powershell
# Assumes a Name match is unambiguous.
Set-Mailbox -Identity "leaver@contoso.com" -ForwardingAddress "Jane Smith"
# If the tenant has two mailboxes whose display Name is "Jane Smith" (or one
# whose Name differs only by a sync-added suffix), this silently forwards to
# the wrong person, or the wrong one of two near-duplicates.
```

## RIGHT

```powershell
# Resolve to a stable identity first, and confirm there is exactly one match.
$targets = Get-Recipient -Filter "DisplayName -eq 'Jane Smith'"
if (@($targets).Count -ne 1) {
    throw "Name 'Jane Smith' matched $(@($targets).Count) recipients; resolve by GUID/PrimarySmtpAddress instead."
}
Set-Mailbox -Identity "leaver@contoso.com" -ForwardingAddress $targets[0].Guid
```

## NOTES

Always confirm a Name-based match before trusting it, especially for
forwarding, permission, and delegation changes made during offboarding, where
a wrong silent match sends mail or access to the wrong person and nothing
flags it. This is distinct from `exo-membership-reads-replica-inconsistent.md`
(a read-consistency problem) -- this is an identity-resolution ambiguity in
the parameter itself, present even against a fully consistent read.
