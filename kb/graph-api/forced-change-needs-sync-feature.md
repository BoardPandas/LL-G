---
tech: graph-api
tags: [entra-connect, cloud-sync, password-reset, forcechangepasswordnextsignin, hybrid, password-hash-sync]
severity: high
---
# On-prem forced password change does not reach M365 unless the sync feature is on

## PROBLEM
In a hybrid tenant with password hash sync, `Set-ADAccountPassword -Reset` plus `ChangePasswordAtLogon` forces the change only on-prem. Users who sign in only to M365 never touch a domain PC, so the flag never reaches Entra and their cloud password stays the temporary one. Everything looks complete in AD (`pwdLastSet = 0`), so the reset is reported as done.

The Entra sync feature `userForcePasswordChangeOnLogonEnabled` (on `/directory/onPremisesSynchronization`) controls this, and it was `false` in the tenant where this was found. Turning it on does not repair resets made before it was on: they have to be repeated.

## WRONG
```powershell
Set-ADAccountPassword -Identity $u -Reset -NewPassword $tmp
Set-ADUser -Identity $u -ChangePasswordAtLogon $true
# AD: pwdLastSet = 0. Entra: no forced change for an M365-only user. Reported as done.
```

## RIGHT
Turn the feature on first, then reset, then verify on the Entra side.

```http
GET   https://graph.microsoft.com/v1.0/directory/onPremisesSynchronization/{id}

PATCH https://graph.microsoft.com/v1.0/directory/onPremisesSynchronization/{id}
{ "features": { "...every existing flag, unchanged...": "...", "userForcePasswordChangeOnLogonEnabled": true } }
```

GET again and confirm every other flag is unchanged. Then reset the accounts, wait for the sync cycle, and check each user:

```http
GET https://graph.microsoft.com/beta/users?$filter=onPremisesSamAccountName eq '{sam}'&$select=onPremisesSamAccountName,passwordProfile,lastPasswordChangeDateTime
# passwordProfile.forceChangePasswordNextSignIn must be true.
# lastPasswordChangeDateTime 1601-01-01T00:00:00Z means pwdLastSet = 0 has synced.
```

## NOTES
- Send the full `features` object in the PATCH, built from the GET, with only the one flag changed. Then re-read it to prove nothing else moved.
- The PATCH needed an app-role grant the automation identity does not normally hold. Check the role name before reusing this, and remove the grant afterwards.
- Once on, the feature stays on tenant-wide. Turning it off later needs the grant again.
- Whether the cloud forces the change without this feature was not tested.
- An immediate read after a write can return stale data. Verify in a separate pass; see [read-after-write-lag](read-after-write-lag.md) and [write-verification-not-from-collection-query](write-verification-not-from-collection-query.md).
