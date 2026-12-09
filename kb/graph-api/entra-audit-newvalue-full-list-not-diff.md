---
tech: graph-api
tags: [graph-api, entra, audit-logs, mfa, authentication-methods]
severity: high
---
# Entra audit log newValue for an authenticator-method event is the whole list, not a diff

## PROBLEM

In Entra directory audit logs, a `StrongAuthenticationPhoneAppDetail` /
authentication-method-registration event's `newValue` is the user's **entire**
(and often truncated) methods list, not a diff showing only the newly added
device. It is tempting to read the audit log entry itself as "here is the new
device," but the log does not distinguish old from new within that value.

## WRONG

```text
# Read the audit log entry for the authentication-method-registration event
# and treat its newValue as "the device that was just registered."
# newValue is the FULL list (possibly truncated), so this can point at a
# device that was registered long before, not the one in question.
```

## RIGHT

```http
GET /users/{id}/authentication/microsoftAuthenticatorMethods
# Compare lastUsedDateTime across the returned methods to tell the old
# registration from the new one -- not audit-log position or recency of the
# log entry itself.
```

## NOTES

This matters most in incident/compromise triage, where misidentifying which
authenticator registration is the attacker's leads to removing the wrong
device, or leaving the attacker's registration in place.
