---
tech: react
tags: [refactor, layout, tabs, panels, permissions, inline-edit, redesign]
severity: high
---
# Removing a panel can silently remove a field's only editor

## PROBLEM
UI redesigns that delete a tab, panel or sidebar section move "the fields" somewhere else, but people check the move against what they *think* each field looks like. A field that seems editable in the header may only be displayed there, with its sole editor inside the panel being deleted. Nothing fails: the build, types and tests pass, and the field simply becomes read-only for everyone.

The same redesign has a permission twin. A tab gated on a role because one section needs that role (say an admin-only audit history) quietly hides everything else later moved into it from every other role.

## WRONG
```tsx
// Header: looks like the place you change the requester, but is plain text.
<span>{ticket.requester_name}</span>

// Rail panel being deleted: the ONLY editor for the field.
<RequesterSelect ticketId={ticket.id} onChanged={onFieldChange} />

// Whole tab gated because one section needs admin; time tracking then moved in.
const tabs = isAdmin ? ["customer", "activity"] : ["customer"]
```

## RIGHT
```tsx
// Before deleting the container, list every editor it holds and give each a new home.
// grep -rn "RequesterSelect\|CategorySelect\|TagEditor" src  -> every usage
<RequesterSelect ticketId={ticket.id} onChanged={onFieldChange}>
  <span>{ticket.requester_name ?? "No requester"}</span>
</RequesterSelect>

// Gate the section that needs the permission, not the tab that now holds other content.
const tabs = ["customer", "activity"]
{isAdmin && <HistorySection />}
```

## NOTES
- Checklist: for each control in the container being removed, find its editor component, grep its usages, and confirm one remains after the move. Then render the page as the least-privileged role.
- Moved controls also leave any container-level read-only guard (such as a disabled `<fieldset>` for locked records); give each moved control an explicit disabled or read-only prop.
- Related: [A remembered tab backed by an endpoint the viewer cannot call](remembered-tab-backed-by-forbidden-endpoint.md). Gating by role is right for a tab that holds only the forbidden content; once other content moves in, move the gate down to that section.
