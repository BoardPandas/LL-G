---
tech: teams-sharepoint
tags: [sharepoint, graph-api, b2b, guest-access, cross-tenant]
severity: high
---
# SharePoint "org doesn't allow download" names the file owner's org, not the viewer's

## PROBLEM

When a Graph/SharePoint file download is blocked with "Your organization
doesn't allow you to download this file," the restriction named is the
**file owner's** tenant policy, not the requesting/viewing user's. For a B2B
guest hitting this, investigating the guest's home tenant policy finds
nothing wrong, because the policy that actually applies is the resource
tenant's, which the error message never names.

## WRONG

```text
# Guest reports the download is blocked. Check the guest's own tenant's
# sharing/download restrictions -- they look fine, so the ticket stalls.
```

## RIGHT

```http
# Resolve the real owning (resource) tenant from the guest's own sign-in
# activity, then look it up by tenant ID.
GET /auditLogs/signIns?$filter=userId eq '<guestObjectId>'
# -> look for crossTenantAccessType eq 'b2bCollaboration' and read resourceTenantId

GET /tenantRelationships/findTenantInformationByTenantId(tenantId='<resourceTenantId>')
# Works app-only; returns the owning org's display name and verified domains.
```

## NOTES

Once the actual owning tenant is identified, its SharePoint/OneDrive
download-restriction policy (not the guest's home tenant's) is the one to
check and, if appropriate, adjust or request an exception for.
