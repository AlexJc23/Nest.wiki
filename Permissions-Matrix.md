# Permissions Matrix

This document defines role-based access rules for the Nest platform at both the UI and API level.

Permissions are enforced server-side and reflected in the frontend through visible but restricted actions.

---

## Roles

- **Admin**  
  Full control over group configuration and all group-owned content.

- **Manager**  
  Elevated privileges for moderation and coordination within a group, without access to group configuration.

- **Member**  
  Standard participant with content creation and interaction privileges.

---

## Permissions Table

| Action                              | Admin | Manager | Member |
|-------------------------------------|:-----:|:-------:|:------:|
| View groups                         |  ✅   |   ✅    |   ✅   |
| View group content                  |  ✅   |   ✅    |   ✅   |
| Create post                         |  ✅   |   ✅    |   ✅   |
| Comment on post                     |  ✅   |   ✅    |   ✅   |
| Like post                           |  ✅   |   ✅    |   ✅   |
| Delete own post                     |  ✅   |   ✅    |   ✅   |
| Delete any post                     |  ✅   |   ✅    |   ❌   |
| Delete comments                     |  ✅   |   ✅    |   ❌   |
| Create event                        |  ✅   |   ✅    |   ❌   |
| Delete event                        |  ✅   |   ✅    |   ❌   |
| Manage group settings               |  ✅   |   ✅    |   ❌   |
| Create announcement                 |  ✅   |   ❌    |   ❌   |
| Delete announcement                 |  ✅   |   ❌    |   ❌   |


---

## Group Ownership Rules

- The user who creates a group is considered its **owner**.
- Group owners are automatically granted **admin** privileges.
- Only admins (including the group creator) may manage group settings.


---

## Enforcement Notes

- Unauthorized actions return `403 Forbidden`.
- Restricted actions remain visible in the UI but are disabled with explanation.
- Moderation privileges are limited to admins and managers.
- Backend authorization is always the source of truth.
