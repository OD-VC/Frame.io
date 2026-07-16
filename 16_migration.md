# Frame.io Legacy API to V4 Migration Guide

**Source:** https://next.developer.frame.io/platform/docs/resources/migration
**Captured:** 16 July 2026

## Introduction

The Frame.io V4 API is a redesign of the Legacy API, often referred to as *V2 endpoints* or *Frame.io V3 API*. The redesign takes full advantage of the new capabilities and features of Frame V4 while maintaining all the relevant functionality of the Legacy API. This guide outlines the key differences and provides step-by-step migration guidance.

## Migration Checklist

- For V4-migrated accounts not yet administered via the Adobe Admin Console, you can continue to use Legacy Developer tokens managed in the Frame.io developer site, adding a header with key `x-frameio-legacy-token-auth` and value `true` to your API requests. Otherwise, follow the Adobe Developer Console Managed Authentication steps below.
- All legacy API routes will need to be mapped to the new V4 API routes and JSON payloads (see the mapping tables below).
- **Test thoroughly.** Because there are many changes, test with a V4 account to ensure the new API works as expected.
- Implement a dedicated login method for V4 due to separate Auth URLs. The V4 Auth URL is different from the Legacy API, will not return accounts not yet upgraded to V4, and should be treated as a separate integration.
- For endpoints not in the mapping table, contact support@frame.io.

## Adobe Developer Console Managed Authentication

For V4-migrated accounts managed through the [Adobe Developer Console](https://developer.adobe.com/developer-console/), use the V4 API with OAuth 2.0:

1. **Create a project in the Adobe Developer Console** and add Frame.io as a product.
2. **Authenticate** (skip if your V4 account is not yet managed via the Adobe Admin Console):
   - **User authentication**: Client ID and/or Client Secret, requiring a user login with username and password.
   - **Server-to-server authentication**: Client ID and Client Secret, no user in the loop.
3. **JWT Bearer Auth**: for every API request, pass the auth token via the `Authorization` header with value `Bearer <IMS_ACCESS_TOKEN>`.

## Endpoint Mappings (Legacy API to V4)

If using legacy developer token authentication, add the `x-frameio-legacy-token-auth: true` header to all API requests.

General notes:

- Request and response payloads may be different.
- "Teams" in Legacy API = "Workspaces" in V4.
- "Assets" in Legacy API are now split into "Files", "Folders", and "Version Stacks" in V4.
- Permissions and roles differ in V4 (workspace and project user roles), changing endpoint structure.

### 1. Accounts & User Info

| Legacy | V4 | Notes |
|---|---|---|
| GET `/v2/accounts` | GET `/v4/accounts` | V4 returns all accounts the user can access. |
| GET `/v2/accounts/{account_id}` | N/A | Info about a specific account is in the list accounts endpoint. |
| GET `/v2/me` | GET `/v4/me` | Fetch current user's profile. |
| GET `/v2/accounts/{account_id}/membership` | N/A | Roles/permissions handled via workspace and project permissions. |

### 2. Workspaces (Replaced Team Endpoints)

| Legacy | V4 | Notes |
|---|---|---|
| GET `/v2/accounts/{account_id}/teams` | GET `/v4/accounts/{account_id}/workspaces` | "teams" → "workspaces". |
| POST `/v2/accounts/{account_id}/teams` | POST `/v4/accounts/{account_id}/workspaces` | Body similar (name, etc.); response is a workspace object. |
| GET `/v2/teams/{team_id}` | GET `/v4/accounts/{account_id}/workspaces/{workspace_id}` | Team ID → Workspace ID. |
| GET `/v2/teams/{team_id}/members` | GET `/v4/accounts/{account_id}/workspaces/{workspace_id}/users` | Returns all users in a workspace. |
| POST `/v2/teams/{team_id}/members` | PATCH `/v4/accounts/{account_id}/workspaces/{workspace_id}/users/{user_id}` | Add or update user role in workspace. |
| GET `/v2/teams/{team_id}/membership` | N/A | Handled via workspace and project permissions. |

### 3. Projects

| Legacy | V4 | Notes |
|---|---|---|
| GET `/v2/teams/{team_id}/projects` | GET `/v4/accounts/{account_id}/workspaces/{workspace_id}/projects` | Must provide both `account_id` and `workspace_id` in V4. |
| GET `/v2/projects/shared` | N/A | Not currently supported in V4. |
| POST `/v2/teams/{team_id}/projects` | POST `/v4/accounts/{account_id}/workspaces/{workspace_id}/projects` | Body similar: `{ "name": "MyProject", ... }`. |
| GET `/v2/projects/{project_id}` | GET `/v4/accounts/{account_id}/projects/{project_id}` | Requires `account_id` and `project_id`. |
| PUT `/v2/projects/{project_id}` | PATCH `/v4/accounts/{account_id}/workspaces/{workspace_id}/projects/{project_id}` | V4 uses PATCH for partial updates. |
| DELETE `/v2/projects/{project_id}` | DELETE `/v4/accounts/{account_id}/workspaces/{workspace_id}/projects/{project_id}` | Removes project. |
| GET `/v2/projects/{project_id}/collaborators` | GET `/v4/accounts/{account_id}/projects/{project_id}/users` | Closest equivalent to legacy collaborators endpoint. |
| POST `/v2/projects/{project_id}/collaborators` | PATCH `/v4/accounts/{account_id}/projects/{project_id}/users/{user_id}` | Add or remove users from a project. |

### 4. Folders

| Legacy | V4 | Notes |
|---|---|---|
| GET `/v2/assets/{asset_id}/children` | GET `/v4/accounts/{account_id}/folders/{folder_id}/children` | If your `asset_id` was a folder, it's now `folder_id`. |
| POST `/v2/assets/{parent_asset_id}/children` | POST `/v4/accounts/{account_id}/folders/{folder_id}/folders` | Legacy used `"type": "folder"`; V4 uses `{"data": {"name": "Folder name"}}`. |
| GET `/v2/assets/{asset_id}` | GET `/v4/accounts/{account_id}/folders/{folder_id}` | V4 requires `folder_id` and `account_id` in path. |
| PUT `/v2/assets/{asset_id}` | PATCH `/v4/accounts/{account_id}/folders/{folder_id}` | Body: `{"data": {"name": "New Folder Name"}}`. |
| DELETE `/v2/assets/{asset_id}` | DELETE `/v4/accounts/{account_id}/folders/{folder_id}` | Removes folder. |
| N/A | GET `/v4/accounts/{account_id}/folders/{folder_id}/folders` | Lists folders in a given folder. Get `root_folder_id` from the show project route to list folders at the top level. |

### 5. Version Stacks

| Legacy | V4 | Notes |
|---|---|---|
| POST `/v2/assets/{destination_folder}/copy` | POST `/v4/accounts/{account_id}/version_stacks/{version_stack_id}/copy` | V4: copy a version stack. |
| POST `/v2/assets/{asset_id}/version` | POST `/v4/accounts/{account_id}/folders/{folder_id}/version_stacks` | Create a version stack. Requires 2–10 file IDs in the request body. |
| POST `/v2/assets/{asset_id}/version` | PATCH `/v4/accounts/{account_id}/files/{file_id}/move` | Move a file to an existing version stack — use the `version_stack_id` as the `parent_id` in the request body. |
| GET `/v2/assets/{asset_id}/children` | GET `/v4/accounts/{account_id}/version_stacks/{version_stack_id}/children` | List children (files/versions) in a version stack. |
| N/A | GET `/v4/accounts/{account_id}/folders/{folder_id}/version_stacks` | List version stacks in a folder. |
| N/A | PATCH `/v4/accounts/{account_id}/version_stacks/{version_stack_id}/move` | Move a version stack to another folder. |
| GET `/v2/assets/{asset_id}` | GET `/v4/accounts/{account_id}/version_stacks/{version_stack_id}` | Show version stack details. |
| DELETE `/v2/assets/{asset_id}/unversion` | N/A | Un-versioning is not currently supported in V4. |

### 6. Files

Note: there are two endpoints for creating files in V4 (local and remote/S3 upload).

| Legacy | V4 | Notes |
|---|---|---|
| POST `/v2/assets/{parent_asset_id}/children` | POST `/v4/accounts/{account_id}/folders/{folder_id}/files/local_upload` | V4: `account_id` and `folder_id` in path; `file_size` and `name` in payload. |
| N/A | POST `/v4/accounts/{account_id}/folders/{folder_id}/files/remote_upload` | `account_id` and `folder_id` in path; `source_url` and `name` in payload. |
| GET `/v2/assets/{asset_id}` | GET `/v4/accounts/{account_id}/files/{file_id}` | Show file details — many includes available for additional detail. |
| N/A | GET `/v4/accounts/{account_id}/files/{file_id}/status` | Get status of a remote upload. |
| PUT `/v2/assets/{asset_id}` | PATCH `/v4/accounts/{account_id}/files/{file_id}` | Update file name. |
| DELETE `/v2/assets/{asset_id}` | DELETE `/v4/accounts/{account_id}/files/{file_id}` | 204 No Content on success. |

### 7. Comments

Most V4 API comment capabilities are currently supported. **Coming soon:** comment reactions (emojis), viewing/modifying comment completion status, comment impressions.

The "timestamp" field represents the framestamp the comment is left on (starting from 1), not the timestamp.

| Legacy | V4 | Notes |
|---|---|---|
| GET `/v2/assets/{asset_id}/comments` | GET `/v4/accounts/{account_id}/files/{file_id}/comments` | Lists comments on a file. |
| POST `/v2/assets/{asset_id}/comments` | POST `/v4/accounts/{account_id}/files/{asset_id}/comments` | Body similar: `{"text":"Nice","timestamp":12.3}`. |
| GET `/v2/comments/{comment_id}` | GET `/v4/accounts/{account_id}/comments/{comment_id}` | Fetch single comment by ID. |
| PUT `/v2/comments/{comment_id}` | PATCH `/v4/accounts/{account_id}/comments/{comment_id}` | Update text, time, etc. |
| DELETE `/v2/comments/{comment_id}` | DELETE `/v4/accounts/{account_id}/comments/{comment_id}` | Remove comment. |
| GET `/v2/comments/{comment_id}/impressions` | N/A | Impressions not currently supported in V4. |

### 8. Shares (Review Links / Presentations)

In Frame V4, share links are no longer split between review and presentation links. The share link can be configured with different styling to match the review or presentation experience.

**Note: interacting with legacy review links and presentations via the V4 API is not supported.**

| Legacy | V4 | Notes |
|---|---|---|
| GET `/v2/projects/{project_id}/review_links` | GET `/v4/accounts/{account_id}/projects/{project_id}/shares` | Lists shares in a project (excludes legacy review links and presentations). |
| POST `/v2/projects/{project_id}/review_links` | POST `/v4/accounts/{account_id}/projects/{project_id}/shares` | Body e.g. `{"data":{"name":"Review Link","type":"review"}}`. |
| POST `/v2/review_links/{link_id}/assets` | POST `/v4/accounts/{account_id}/shares/{share_id}/assets` | Supports files, folders, and version stacks. |
| N/A | DELETE `/v4/accounts/{account_id}/shares/{share_id}/assets/{asset_id}` | Remove asset from share. |
| DELETE `/v2/review_links/{link_id}` | DELETE `/v4/accounts/{account_id}/shares/{share_id}` | Delete the share link. |
| PUT `/v2/review_links/{review_link_id}` | PATCH `/v4/accounts/{account_id}/shares/{share_id}` | Update the share link. |

### 9. Webhooks

Webhooks used in V3 will be migrated over and mostly function the same. **On migration they will be disabled and need to be enabled to function.** Changes are required for asset events, now split into files and folders. New V4-specific events: `metadata.value.updated`, collection-related events, and share-related events.

| Legacy | V4 | Notes |
|---|---|---|
| POST `/v2/teams/{team_id}/hooks` | POST `/v4/accounts/{account_id}/workspaces/{workspaces_id}/webhooks` | Provide `{"data":{"url":"...","events":["file.created",...]}}`. |
| GET `/v2/accounts/{account_id}/webhooks` | GET `/v4/accounts/{account_id}/workspaces/{workspaces_id}/webhooks` | Per workspace — to get all for an account, iterate workspaces. |
| GET `/v2/hooks/{hook_id}` | GET `/v4/accounts/{account_id}/webhooks/{webhook_id}` | Get webhook info. |
| PUT `/v2/hooks/{hook_id}` | PATCH `/v4/accounts/{account_id}/webhooks/{webhook_id}` | Update webhook settings (experimental). |
| DELETE `/v2/hooks/{hook_id}` | DELETE `/v4/accounts/{account_id}/webhooks/{webhook_id}` | Removes the webhook (experimental). |

### 10. Custom Actions

Custom actions from V3 will be migrated but require modification to requests and response handling. **On migration they will be disabled and need to be enabled.** The custom actions endpoints are currently in the **experimental API** and require the header `api-version: experimental`.

| Legacy | V4 | Notes |
|---|---|---|
| POST `/v2/teams/{team_id}/actions` | POST `/v4/accounts/{account_id}/workspaces/{workspace_id}/actions` | Create a custom action in a workspace. |
| DELETE `/v2/actions/{action_id}` | DELETE `/v4/accounts/{account_id}/actions/{action_id}` | Delete a custom action. |
| PUT `/v2/actions/{action_id}` | PATCH `/v4/accounts/{account_id}/actions/{action_id}` | Update custom action details. |
| GET `/v2/teams/{team_id}/actions` | GET `/v4/accounts/{account_id}/workspaces/{workspace_id}/actions` | List custom actions in a given workspace. |
| GET `/v2/actions/{action_id}` | GET `/v4/accounts/{account_id}/actions/{action_id}` | Show custom action details. |

## Migration Steps

1. **Adjust** any unsupported Legacy V2 endpoints.
2. **Update base URLs** from `api.frame.io/v2/...` to `api.frame.io/v4/...`.
3. **Update API requests** in your code to reference the new endpoints schema.
4. **Update JSON payloads** of request/response schemas to produce and consume the correct fields.
5. **Update terminology**: "teams" → "workspaces"; "assets" → "files/folders"; "review links"/"presentation links" → "shares".
6. **Test** all newly updated endpoints. If you see 403, 404, 422 — confirm endpoints, request payload shape, etc.
7. **Parse** the new detailed error responses; look in the `{"errors": [...]}` JSON response if an API call fails.
8. **Deploy** to production once validated with a V4 Frame.io account.

## Error Handling & Common Issues

Some routes give errors with custom descriptions that may differ slightly.

- **400** Bad Request: check payload accuracy.
- **401** Unauthorized: invalid or missing authorization token.
- **403** Forbidden: missing scope or user lacks access.
- **404** Not Found: confirm endpoint, API version, or IDs.
- **422** Unprocessable Entity: validate request data.
- **429** Too Many Requests: implement retry with backoff.
- **500** Internal Server Error: retry after a brief delay.

## SDK Support

There is a Python SDK available (similar to the Legacy SDK) and, for the first time, a TypeScript SDK. These SDKs have similar functionality but completely different methods — if updating from the Legacy SDK to the V4 SDK, update your code accordingly.

- [Getting Started — SDKs](https://next.developer.frame.io/platform/docs/getting-started#sdks)
- [Python SDK](https://next.developer.frame.io/platform/docs/sdk-reference/python-sdk-reference)
- [TypeScript SDK](https://next.developer.frame.io/platform/docs/sdk-reference/type-script-sdk-reference)
