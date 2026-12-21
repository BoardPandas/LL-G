---
tech: graph-api
tags: [403, permissions, sharepoint, sites, lists, document-library, list-create, Sites.Manage.All, Sites.ReadWrite.All, app-only, mcp]
severity: high
---
# Creating a SharePoint list or library via Graph needs Sites.Manage.All (Sites.ReadWrite.All 403s)

## PROBLEM
`POST /sites/{site-id}/lists` returns 403 "Access denied" under app-only auth when the service principal holds `Sites.ReadWrite.All` but not `Sites.Manage.All`. Creating a list or a document library is a site-structure change, and Graph treats it as a "manage" operation, not a "read/write" one.

The 403 is expensive because every nearby call works. `GET /sites/{id}/lists` on the same site returns 200. Reading list items, uploading files and editing drive items all succeed with `Sites.ReadWrite.All`. So consent looks fine, the permission looks fine, and the error sends you down the [403-admin-consent.md](403-admin-consent.md) path, re-checking app role assignments that are already correct. This is the case where consent is NOT the cause.

Microsoft's own doc makes it worse. The [list create](https://learn.microsoft.com/en-us/graph/api/list-create?view=graph-rest-1.0) page lists Application permissions as least privileged `Sites.Manage.All`, higher privileged `Sites.ReadWrite.All`. Read as a ladder, that implies ReadWrite.All is a superset that also works. In practice it was not sufficient.

Observed 2026-10-14 on a client tenant (app-only cert auth through a Graph MCP connector): the POST below 403'd twice with `Sites.ReadWrite.All` (app role `9492366f-7969-46a4-8d15-ed1a20078fff`) assigned. Adding `Sites.Manage.All` (app role `0c0bf378-bf22-4481-8f81-9e89a9b4960a`) made the identical POST return 201 on the very next call.

## WRONG
```text
# SP holds Sites.ReadWrite.All only

GET  /v1.0/sites/{site-id}/lists                       -> 200   (reads fine)

POST /v1.0/sites/{site-id}/lists
{ "displayName": "Management", "list": { "template": "documentLibrary" } }
  -> 403 Access denied

  => "consent must be missing, go re-check the app registration"   # WRONG, consent is fine
```

## RIGHT
```text
# 1. Assign Sites.Manage.All to the service principal (needs AppRoleAssignment.ReadWrite.All)
POST /v1.0/servicePrincipals/{sp-id}/appRoleAssignments
{
  "principalId": "{sp-id}",
  "resourceId":  "{graph-sp-id}",
  "appRoleId":   "0c0bf378-bf22-4481-8f81-9e89a9b4960a"
}
  -> 201

# 2. Retry the identical create
POST /v1.0/sites/{site-id}/lists
{ "displayName": "Management", "list": { "template": "documentLibrary" } }
  -> 201
```

If adding the permission is not an option, have a site owner create the list or library in the SharePoint UI and use Graph for everything after that.

## NOTES
- Tell: `GET .../lists` is 200 and `POST .../lists` is 403 on the same site with the same token. Consent problems do not split read and write on one resource like that. Jump straight to checking for `Sites.Manage.All`.
- App role ids on the Microsoft Graph service principal: `Sites.ReadWrite.All` = `9492366f-7969-46a4-8d15-ed1a20078fff`, `Sites.Manage.All` = `0c0bf378-bf22-4481-8f81-9e89a9b4960a`.
- No propagation wait was needed through the MCP: the create succeeded on the first call after the role assignment. A long-lived cached token elsewhere (an open `Connect-MgGraph` session) will still need a reconnect, see [permission-propagation.md](permission-propagation.md).
- Related: [403-admin-consent.md](403-admin-consent.md) is the usual 403 cause and this entry is its counter-example. [onedrive-search-permissions.md](onedrive-search-permissions.md) is the same shape one rung down (`Files.ReadWrite.All` is not enough for search, `Sites.ReadWrite.All` is). [onedrive-invite-blocked-on-default-library.md](onedrive-invite-blocked-on-default-library.md) covers the next rung, where even `Sites.FullControl.All` on Graph is not enough and you need the SharePoint resource.
