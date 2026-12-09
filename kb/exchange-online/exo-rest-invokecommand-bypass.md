---
tech: exchange-online
tags: [exchange-online, powershell, rest, app-only, admin-api]
severity: medium
---
# Exchange Online admin cmdlets work over plain REST via InvokeCommand, bypassing PowerShell entirely

## PROBLEM

When PowerShell itself is unusable on a host (a broken crypto stack, no pwsh
available, a container image with no PowerShell at all), it is easy to assume
Exchange Online administration is blocked until that is fixed. It is not: the
EXO v3 module's REST-backed cmdlets are a thin wrapper over a documented admin
API that can be called directly with any HTTP client. Fighting the PowerShell
environment is wasted effort when the goal is just running a cmdlet.

## WRONG

```text
# Spend time repairing pwsh's OpenSSL/crypto stack, pinning module versions,
# or standing up a Windows jump box, just to run one Get-Mailbox or Set-Mailbox
# call, because "EXO = PowerShell".
```

## RIGHT

```python
# Build a client-assertion JWT for the app registration, get a token scoped to
# outlook.office365.com/.default, then call the admin REST API directly.
import requests

token = get_token_via_client_assertion(tenant_id, client_id, cert_private_key)  # .default scope: outlook.office365.com/.default

resp = requests.post(
    f"https://outlook.office365.com/adminapi/beta/{tenant_id}/InvokeCommand",
    headers={
        "Authorization": f"Bearer {token}",
        "X-AnchorMailbox": admin_upn,
        "Content-Type": "application/json",
    },
    json={
        "CmdletInput": {
            "CmdletName": "Get-Mailbox",
            "Parameters": {"Identity": "user@example.com"},
        }
    },
)
```

## NOTES

`X-AnchorMailbox` must be set to a real admin UPN in the tenant; omitting it or
using a bogus value produces confusing auth errors rather than a clear "missing
header" message. This is the same underlying surface EXO PowerShell itself
calls, so anything that works in `Invoke-Command`/`Get-Mailbox` works here with
the cmdlet name and parameters passed as JSON. Related but distinct: see
`get-exomailbox-unknown-compression-method.md` and
`exo-getresponseheader-pwsh76.md` (powershell shelf) for separate EXO v3
*module*-transport failures this REST path also sidesteps.
