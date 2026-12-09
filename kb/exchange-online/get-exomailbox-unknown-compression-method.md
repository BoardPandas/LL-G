---
tech: exchange-online
tags: [exchange-online, powershell, exo-v3, transport]
severity: high
---
# Get-EXOMailbox / Get-EXOMailboxStatistics fail with "unknown compression method"; classic cmdlets work

## PROBLEM

The EXO v3 module's REST-backed cmdlets (`Get-EXOMailbox`,
`Get-EXOMailboxStatistics`, and similarly `Search-AdminAuditLog`) can fail
outright with an "unknown compression method" transport error on some
connections, while the classic RPS-backed cmdlets (`Get-Mailbox`,
`Get-MailboxStatistics`) succeed against the very same tenant and session in
the same script run. This was observed independently against two different
tenants within the same week, so it is a real EXO-connector compatibility
gap, not a one-off fluke or a bad network blip.

## WRONG

```powershell
# Retrying the EXO-prefixed cmdlet, or treating the error as transient.
try {
    Get-EXOMailbox -Identity $upn
} catch {
    Start-Sleep -Seconds 5
    Get-EXOMailbox -Identity $upn   # fails the same way again
}
```

## RIGHT

```powershell
# Fall back to the classic RPS-backed cmdlet when the EXO-prefixed one throws
# this specific transport error.
try {
    Get-EXOMailbox -Identity $upn
} catch {
    if ($_.Exception.Message -match 'unknown compression method') {
        Get-Mailbox -Identity $upn
    } else {
        throw
    }
}
```

## NOTES

This is a different symptom than `app-only-401-propagation.md` (which masks a
genuine 401 as a `GetResponseHeader` error) and than the powershell shelf's
`exo-getresponseheader-pwsh76.md` (ExchangeOnlineManagement 3.10.0 cmdlets
throwing `GetResponseHeader` on PowerShell 7.6+, fixed by pinning to 3.9.2).
Pinning the module version is the first thing to try if this recurs, but the
observed workaround here -- falling back to the classic cmdlet -- works even
when version pinning is not an option (e.g. the module version is fixed by
the host image).
