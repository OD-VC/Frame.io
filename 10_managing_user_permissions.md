# Managing User Permissions

**Source:** https://next.developer.frame.io/platform/docs/guides/managing-user-permissions
**Captured:** 16 July 2026

This guide explains how to manage user permissions with the Frame.io V4 API — how permissions work at the Account, Workspace, and Project levels, and which endpoints to use at each.

---

## Permission Levels

Permissions are managed across Account, Workspace, and Project levels, each with its own set of roles:

```
Account
│
├── (admin)  - full access to all Workspaces, Projects, and Restricted Projects
│
└── (member)
        │
        ├── Workspace - (full_access | editor | edit_only | commenter | viewer)
        │       │
        │       └── Project - (full_access | editor | edit_only | commenter | viewer)
        │
        └── Restricted Project - (members require direct invite)
```

Every user has an account role. Through the API, you can set a user's role to `admin` or `member`. Account Admins have full access to all Workspaces and Projects. Account Members can be selectively added to the Workspaces and Projects they need.

When you add an Account Member to a Workspace, the permission level you assign (`full_access`, `editor`, `edit_only`, `commenter`, or `viewer`) applies to all existing and future Projects within it. That same Account Member can be added to a specific Project within that Workspace at a different level (e.g. `editor`), which applies whenever they access that Project; their Workspace-level permissions continue to apply for all other Projects.

Project assignments are separate from Workspace assignments: removing an Account Member from the Workspace leaves any direct Project-level permissions intact.

Restricted Projects are the exception — Account Members always require a direct invite.

## Account Level Permissions

| Role | Permissions | Configurable via API | Endpoint |
|---|---|---|---|
| Owner | Full access to all Workspaces and Projects. One per account | No | — |
| `admin` | Full access to all Workspaces and Projects | Yes | `PATCH /accounts/:account_id/users/:user_id` |
| `member` | Permissions set at Workspace and/or Project level | Yes | `PATCH /accounts/:account_id/users/:user_id` |
| Reviewer | Access only through share links. Created when a user is added to a secure share | No | — |

Account Admins have full access everywhere. To limit an Admin's access to specific resources, first change their account role to Member, then add them to the Workspaces or Projects they need.

Examples:

```bash
# List users in an account
curl https://api.frame.io/v4/accounts/:account_id/users \
     -H "Authorization: Bearer <token>"

# Change a user's account role
curl -X PATCH https://api.frame.io/v4/accounts/:account_id/users/:user_id \
 -H "Authorization: Bearer <token>" \
 -H "Content-Type: application/json" \
 -d '{ "data": { "role": "member" } }'

# Set a user's project role
curl -X PATCH https://api.frame.io/v4/accounts/:account_id/projects/:project_id/users/:user_id \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "data": { "role": "edit_only" } }'
```

### Account Permissions Endpoints

- `GET https://api.frame.io/v4/accounts/:account_id/users` — lists users in a given account, including user details (ID, name, email) and their account role.
- `PATCH https://api.frame.io/v4/accounts/:account_id/users/:user_id` — updates a user's role for the account. **Currently an experimental endpoint.**

---

## Workspace Level Permissions

When you add an Account Member to a Workspace, they have that permission level on all Projects within it. Workspaces are invite-only, so Account Members only see the Workspaces they are added to.

| Role | Permissions |
|---|---|
| `full_access` | Upload, manage, share, comment, view, download, manage settings, and invite users |
| `editor` | Upload, manage, share, comment, view, download |
| `edit_only` | Upload, manage, comment, view. Cannot share or download |
| `commenter` | View and comment |
| `viewer` | View only |

### Workspace Permissions Endpoints

- `GET https://api.frame.io/v4/accounts/:account_id/workspaces/:workspace_id/users` — lists users with access to a given workspace, with details and role.
- `PATCH https://api.frame.io/v4/accounts/:account_id/workspaces/:workspace_id/users/:user_id` — updates the user's role if already added, or adds them with the given role.
- `DELETE https://api.frame.io/v4/accounts/:account_id/workspaces/:workspace_id/users/:user_id` — removes a user from a given workspace.

---

## Project Level Permissions

Projects use the same permission levels as Workspaces. Add a user directly to a Project when they need access to that specific Project only, or a different permission level than their Workspace assignment. Users do not need Workspace access to be added to a Project.

| Role | Permissions |
|---|---|
| `full_access` | Upload, manage, share, comment, view, download, manage settings, and invite users |
| `editor` | Upload, manage, share, comment, view, download |
| `edit_only` | Upload, manage, comment, view. Cannot share or download |
| `commenter` | View and comment |
| `viewer` | View only |

**Example: add a user to a Project**

```bash
curl -X PATCH https://api.frame.io/v4/accounts/:account_id/projects/:project_id/users/:user_id \
     -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -d '{ "data": { "role": "full_access" } }'
```

### Restricted Projects

Restricted Projects require a direct invite. Workspace access does not carry over — users can only access a Restricted Project if added directly. Account Admins and Owners are the exception and have access to all Restricted Projects.

### Project Permissions Endpoints

- `GET https://api.frame.io/v4/accounts/:account_id/projects/:project_id/users` — lists users with access to a given project, with details and role.
- `PATCH https://api.frame.io/v4/accounts/:account_id/projects/:project_id/users/:user_id` — updates the user's role if already added, or adds them with the given role.
- `DELETE https://api.frame.io/v4/accounts/:account_id/projects/:project_id/users/:user_id` — removes a user from a given project.

---

## Resources

- [Frame.io Developer Forum](https://forum.frame.io/)
- [Help Center: User Roles and Permissions](https://help.frame.io/en/articles/9875389-user-roles-and-permissions)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#prefer-attribute-and-relationship-based-access-control-over-rbac)

---

**Note for the reconciliation tool:** the service account or user the script authenticates as needs at least `viewer` on every Workspace/Project being audited. Restricted Projects will be invisible unless the credential is an Account Admin/Owner or directly invited — a silent coverage gap worth checking during the Section 12.0 build gate.
