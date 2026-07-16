# Python SDK Reference

**Source:** https://next.developer.frame.io/platform/docs/sdk-reference/python-sdk-reference
**Captured:** 16 July 2026

> Condensed from the source page: every resource, method, and rate limit is preserved; repeated boilerplate (client instantiation, opaque-cursor descriptions) is stated once. Standard pagination params on list endpoints are `after` (opaque cursor from a previous response's links — never construct it yourself), `page_size`, `include_total_count`. All methods accept `request_options: typing.Optional[RequestOptions]`.

## Installation

```bash
pip install frameio
```

## Usage

```python
from frameio import (
    Frameio,
    SelectDefinitionParamsFieldConfiguration,
    SelectDefinitionParamsFieldConfigurationOptionsItem,
)
from frameio.metadata_fields import CreateFieldDefinitionParamsData_Select

client = Frameio(token="YOUR_TOKEN")
client.metadata_fields.metadata_field_definitions_create(
    account_id="...",
    data=CreateFieldDefinitionParamsData_Select(
        field_configuration=SelectDefinitionParamsFieldConfiguration(
            enable_add_new=False,
            options=[
                SelectDefinitionParamsFieldConfigurationOptionsItem(display_name="Option 1"),
                SelectDefinitionParamsFieldConfigurationOptionsItem(display_name="Option 2"),
            ],
        ),
        name="Fields definition name",
    ),
)
```

## Async Client

`AsyncFrameio` mirrors `Frameio` with awaitable methods. If constructing a custom httpx client for it, use `httpx.AsyncClient()` rather than `httpx.Client()`.

```python
import asyncio
from frameio import AsyncFrameio

client = AsyncFrameio(token="YOUR_TOKEN")

async def main() -> None:
    await client.metadata_fields.metadata_field_definitions_create(...)

asyncio.run(main())
```

## Exception Handling

Non-success status codes (4xx/5xx) raise a subclass of `ApiError`:

```python
from frameio.core.api_error import ApiError

try:
    client.metadata_fields.metadata_field_definitions_create(...)
except ApiError as e:
    print(e.status_code)
    print(e.body)
```

## Pagination

Paginated requests return a `SyncPager` or `AsyncPager`, usable as generators:

```python
response = client.project_permissions.index(account_id="...", project_id="...", page_size=10)
for item in response:
    ...
# or page-by-page
for page in response.iter_pages():
    ...
```

## Advanced

### Raw response data

`.with_raw_response` returns a raw client exposing `.headers` and `.data`:

```python
response = client.metadata_fields.with_raw_response.metadata_field_definitions_create(...)
print(response.headers)
print(response.data)

pager = client.project_permissions.index(...)
print(pager.response.headers)  # headers for the first page
for page in pager.iter_pages():
    print(page.response.headers)  # headers per page
```

### Retries

Automatic retries with exponential backoff, default limit 2. Retryable statuses: **408, 429, 5xx**. Configure per request:

```python
client.metadata_fields.metadata_field_definitions_create(..., request_options={"max_retries": 1})
```

### Timeouts

Default 60 seconds. Configure at client or request level:

```python
client = Frameio(..., timeout=20.0)
client.metadata_fields.metadata_field_definitions_create(..., request_options={"timeout_in_seconds": 1})
```

### Custom client

```python
import httpx
client = Frameio(
    ...,
    httpx_client=httpx.Client(
        proxy="http://my.test.proxy.example.com",
        transport=httpx.HTTPTransport(local_address="0.0.0.0"),
    ),
)
```

---

## Reference

### Auth

Three classes (async variants prefixed `Async`): `ServerToServerAuth` (client_credentials grant, no user, no refresh token — SDK re-mints from client credentials automatically), `WebAppAuth` (authorization_code, requires client secret), `SPAAuth` (authorization_code + PKCE, no secret).

```python
from frameio import Frameio
from frameio.auth import ServerToServerAuth

auth = ServerToServerAuth(client_id="YOUR_CLIENT_ID", client_secret="YOUR_CLIENT_SECRET")
client = Frameio(token=auth.get_token)   # pass the method reference, not a call
```

Common constructor parameters: `client_id`, `client_secret` (S2S/WebApp), `redirect_uri` (WebApp/SPA), `scopes` (S2S default `openid AdobeID frame.s2s.all`), `ims_base_url` (default production), `http_client` (optional httpx.Client), `on_token_refreshed` (callback), `timeout` (default 30), `max_retries` (default 2), `refresh_buffer` (default 60 seconds).

Common methods: `get_token() -> str` (returns valid token, refreshing if necessary), `authenticate()` (S2S explicit fetch), `get_authorization_url(state)` (WebApp returns str; SPA returns `AuthorizationUrlResult` with `.url` and `.code_verifier`), `exchange_code(code, [code_verifier])`, `refresh()`, `revoke()`, `export_tokens()`, `import_tokens(data)`.

`AuthorizationUrlResult`: frozen dataclass with `url: str` and `code_verifier: str`.

Shutdown: call `close_clients()` (sync) or `await aclose_clients()` (async) from `frameio.auth` to release module-level HTTP connections.

#### Auth Exceptions

All inherit from `FrameioAuthError`:

| Exception | Description |
|---|---|
| `FrameioAuthError` | Base exception for all `frameio.auth` errors. |
| `AuthenticationError` | Token exchange or refresh failed. Has `error_code` and `error_description`. |
| `TokenExpiredError` | Refresh token is expired; re-authentication is required. |
| `ConfigurationError` | Required configuration is missing or invalid. |
| `NetworkError` | Network request failed (timeout, connection error, etc.). |
| `RateLimitError` | API returned 429 and retries are exhausted. Has `retry_after`. |
| `PKCEError` | PKCE verification failed. |

### Metadata

| Method | Purpose | Rate limit |
|---|---|---|
| `client.metadata.bulk_update(account_id, project_id, data)` | Update metadata values across multiple files. `data` is `BulkUpdateMetadataParamsData(file_ids=[...], values=[BulkUpdateMetadataParamsDataValuesItem(field_definition_id=..., value=...)])` | **10/min per account_user** |
| `client.metadata.show(account_id, file_id, show_null=True)` | Show the metadata of a file. `show_null` optionally includes fields with null values. | **100/min per account_user** |

### Metadata Fields (account-level custom field definitions)

| Method | Purpose | Rate limit |
|---|---|---|
| `client.metadata_fields.metadata_field_definitions_index(account_id, [include="creator"], pagination...)` | List account-level field definitions. | **100/min per account_user** |
| `client.metadata_fields.metadata_field_definitions_create(account_id, data)` | Create account-level field definitions. | **10/min per account_user** |
| `client.metadata_fields.metadata_field_definitions_update(account_id, field_definition_id, data)` | Update account-level field definitions. | **10/min per account_user** |
| `client.metadata_fields.metadata_field_definitions_delete(account_id, field_definition_id)` | Delete account-level field definitions. | **60/min per account_user** |

### Project Permissions

| Method | Purpose | Rate limit |
|---|---|---|
| `client.project_permissions.index(account_id, project_id, [include_deactivated], pagination...)` | List user roles for a project. | **100/min per account_user** |
| `client.project_permissions.project_user_roles_update(account_id, project_id, user_id, data=UpdateUserRolesParamsData(role="editor"))` | Update (or add with) role in a project. | **10/min per account_user** |
| `client.project_permissions.delete(account_id, project_id, user_id)` | Remove a user from a project. | **60/min per account_user** |

### Projects

| Method | Purpose | Rate limit |
|---|---|---|
| `client.projects.index(account_id, workspace_id, [include="owner"], pagination...)` | List projects in a workspace. | **100/min per account_user** |
| `client.projects.show(account_id, project_id, [include="owner"])` | Show project details (includes `root_folder_id`). | **100/min per account_user** |
| `client.projects.create(account_id, workspace_id, data=ProjectParamsData(name=..., restricted=...))` | Create project. | **10/min per account_user** |
| `client.projects.update(account_id, project_id, data=ProjectUpdateParamsData(name=..., restricted=..., status=...))` | Update project. | **10/min per account_user** |
| `client.projects.delete(account_id, project_id)` | Delete project. | **60/min per account_user** |

### Folders

| Method | Purpose | Rate limit |
|---|---|---|
| `client.folders.index(account_id, folder_id, [include="media_links"], [type="file,folder,version_stack"], pagination...)` | **List the children of a folder** (files, folders, version stacks — filterable by `type`). | **100/min per account_user** |
| `client.folders.list(account_id, folder_id, [include="creator"], pagination...)` | List folders (only) in a folder. | **5/sec per account_user** |
| `client.folders.show(account_id, folder_id, [include="creator"])` | Show folder details. | **100/min per account_user** |
| `client.folders.create(account_id, folder_id, data=FolderCreateParamsData(name=...))` | Create a folder. | **3/sec per account_user** |
| `client.folders.update(account_id, folder_id, data=FolderUpdateParamsData(name=...))` | Update folder. | **10/min per account_user** |
| `client.folders.move(account_id, folder_id, data=FolderMoveParamsData(parent_id=...))` | Move folder. | **10/min per account_user** |
| `client.folders.copy(account_id, folder_id, [copy_metadata], data=FolderCopyParamsData(parent_id=...))` | Copy folder. | **10/min per account_user** |
| `client.folders.delete(account_id, folder_id)` | Delete folder. | **60/min per account_user** |

**Media-links note (applies to `folders.index`, `version_stacks.index`, `files.show`):** including `media_links.original` without download permission → 403. Watermark-required content → request succeeds but unsupported media links are null. Missing transcodes or unfinished processing (status "uploaded" not "transcoded") → null links. **Clients must handle null media links gracefully.**

### Version Stacks

| Method | Purpose | Rate limit |
|---|---|---|
| `client.version_stacks.index(account_id, version_stack_id, [include="media_links"], pagination...)` | List the children (files/versions) in a version stack. | **100/min per account_user** |
| `client.version_stacks.list(account_id, folder_id, [include="media_links"], pagination...)` | List version stacks in a folder. | **5/sec per account_user** |
| `client.version_stacks.show(account_id, version_stack_id, [include="media_links"])` | Show version stack details. | **100/min per account_user** |
| `client.version_stacks.create(account_id, folder_id, data=VersionStackCreateParamsData(file_ids=[...]))` | Create a version stack under the parent folder (2–10 file IDs). | **10/min per account_user** |
| `client.version_stacks.move(account_id, version_stack_id, data=VersionStackMoveParamsData(parent_id=...))` | Move version stack. | **10/min per account_user** |
| `client.version_stacks.copy(account_id, version_stack_id, [copy_metadata], data=VersionStackCopyParamsData(parent_id=...))` | Copy version stack. | **10/min per account_user** |

### Account Permissions

| Method | Purpose | Rate limit |
|---|---|---|
| `client.account_permissions.index(account_id, [include_deactivated], pagination...)` | List user roles for an account. | **100/min per account_user** |

### Accounts

| Method | Purpose | Rate limit |
|---|---|---|
| `client.accounts.index(pagination...)` | List accounts for the current user. | **100/min per account_user** |

### Comments

| Method | Purpose | Rate limit |
|---|---|---|
| `client.comments.index(account_id, file_id, [include="owner"], pagination...)` | List comments on a file. | **100/min per account_user** |
| `client.comments.create(account_id, file_id, [timestamp_as_timecode], data=CreateCommentParamsData(text=..., timestamp=..., annotation=..., page=..., completed=...))` | Create a comment on a file. | **100/min per account_user** |
| `client.comments.show(account_id, comment_id, [include="owner"])` | Show a single comment. | **100/min per account_user** |
| `client.comments.update(account_id, comment_id, [timestamp_as_timecode], data=UpdateCommentParamsData(...))` | Update comment. | **10/min per account_user** |
| `client.comments.delete(account_id, comment_id)` | Delete comment. | **60/min per account_user** |

### Webhooks

| Method | Purpose | Rate limit |
|---|---|---|
| `client.webhooks.index(account_id, workspace_id, [include="creator"], pagination...)` | List webhooks for a workspace. | **100/min per account_user** |
| `client.webhooks.create(account_id, workspace_id, data=WebhookCreateParamsData(name=..., url=..., events=[...]))` | Create a webhook with secret. | **10/min per account** |
| `client.webhooks.show(account_id, webhook_id, [include="creator"])` | Show webhook details. | **100/min per account_user** |
| `client.webhooks.update(account_id, webhook_id, data=WebhookUpdateParamsData(active=..., name=..., url=..., events=[...]))` | Update webhook. | **10/min per account_user** |
| `client.webhooks.delete(account_id, webhook_id)` | Delete webhook. | **60/min per account_user** |

Valid webhook events: `file.created`, `file.deleted`, `file.ready`, `file.updated`, `file.upload.completed`, `file.versioned`, `file.copied`, `folder.created`, `folder.deleted`, `folder.updated`, `folder.copied`, `comment.completed`, `comment.created`, `comment.deleted`, `comment.uncompleted`, `comment.updated`, `customfield.created`, `customfield.updated`, `customfield.deleted`, `metadata.value.updated`, `project.created`, `project.deleted`, `project.updated`, `collection.created`, `collection.updated`, `collection.deleted`, `share.created`, `share.updated`, `share.deleted`, `share.viewed`.

### Workspace Permissions

| Method | Purpose | Rate limit |
|---|---|---|
| `client.workspace_permissions.index(account_id, workspace_id, [include_deactivated], pagination...)` | List user roles for a workspace. | **100/min per account_user** |
| `client.workspace_permissions.workspace_user_roles_update(account_id, workspace_id, user_id, data=UpdateUserRolesParamsData(role="editor"))` | Update (or add with) role in a workspace. | **10/min per account_user** |
| `client.workspace_permissions.workspace_user_roles_delete(account_id, workspace_id, user_id)` | Remove a user from a workspace. | **60/min per account_user** |

### Workspaces

| Method | Purpose | Rate limit |
|---|---|---|
| `client.workspaces.index(account_id, [include="owner"], pagination...)` | List workspaces for an account. | **100/min per account_user** |
| `client.workspaces.show(account_id, workspace_id, [include="creator"])` | Show workspace details. | **100/min per account_user** |
| `client.workspaces.create(account_id, data=WorkspaceParamsData(name=...))` | Create workspace. | **10/min per account_user** |
| `client.workspaces.update(account_id, workspace_id, data=WorkspaceParamsData(name=...))` | Update workspace. | **10/min per account_user** |
| `client.workspaces.delete(account_id, workspace_id)` | Delete workspace. | **60/min per account_user** |

### Shares

| Method | Purpose | Rate limit |
|---|---|---|
| `client.shares.index(account_id, project_id, pagination...)` | List shares on a project. | **100/min per account_user** |
| `client.shares.create(account_id, project_id, data=CreateShareParamsData_Asset(access=..., asset_ids=[...], downloading_enabled=..., expiration=..., name=..., passphrase=...))` | Create share. | **10/min per account_user** |
| `client.shares.show(account_id, share_id)` | Show a single share. | **100/min per account_user** |
| `client.shares.update(account_id, share_id, data=UpdateShareParamsData(...))` | Update share. | **10/min per account_user** |
| `client.shares.delete(account_id, share_id)` | Delete share. | **60/min per account_user** |
| `client.shares.add_asset(account_id, share_id, data=AddAssetParamsData(asset_id=...))` | Add asset to share. | **10/min per account_user** |
| `client.shares.remove_asset(account_id, share_id, asset_id)` | Remove asset from share. | **10/min per account_user** |
| `client.shares.list_reviewers(account_id, share_id, pagination...)` | List share reviewers. | **10/min per account_user** |
| `client.shares.add_reviewers(account_id, share_id, data=AddReviewersToShareParamsData(message=..., reviewers=...))` | Add reviewers by one identifier type: `adobe_user_id`, `email`, or `user_id`. Only `email` can add reviewers without a Frame account membership. | **10/min per account_user** |
| `client.shares.remove_reviewers(account_id, share_id, data=RemoveReviewerParamsData(reviewers=...))` | Remove reviewers by one identifier type. | **10/min per account_user** |

### Files

| Method | Purpose | Rate limit |
|---|---|---|
| `client.files.list(account_id, folder_id, [include="media_links"], pagination...)` | List files in a folder. | **5/sec per account_user** |
| `client.files.show(account_id, file_id, [include="media_links"])` | Show file details (see media-links note above). | **5/sec per account_user** |
| `client.files.create(account_id, folder_id, data=FileCreateParamsData(file_size=..., media_type=..., name=...))` | Legacy create — **replaced by** `create_local_upload` / `create_remote_upload`. | **5/sec per account_user** |
| `client.files.create_local_upload(account_id, folder_id, data=FileCreateLocalUploadParamsData(name=..., file_size=...))` | Create file via local upload (returns `upload_urls`). | **5/sec per account_user** |
| `client.files.create_remote_upload(account_id, folder_id, data=FileCreateRemoteUploadParamsData(name=..., source_url=...))` | Create file via remote upload. | **5/sec per account_user** |
| `client.files.show_file_upload_status(account_id, file_id)` | Show file upload status. | **5/sec per account_user** |
| `client.files.update(account_id, file_id, data=FileUpdateParamsData(name=...))` | Update file details. | **100/min per account_user** |
| `client.files.move(account_id, file_id, data=FileMoveParamsData(parent_id=...))` | Move file to a folder or version stack. | **100/min per account_user** |
| `client.files.copy(account_id, file_id, [copy_metadata], [copy_comments], data=FileCopyParamsData(parent_id=...))` | Copy file. | **100/min per account_user** |
| `client.files.delete(account_id, file_id)` | Delete file. | **100/min per account_user** |

### Users

| Method | Purpose | Rate limit |
|---|---|---|
| `client.users.show()` | Details of the user associated with the bearer token. | **100/min per account_user** |

---

## PyPI

View on [PyPI](https://pypi.org/project/frameio/)

---

## Relevance to the reconciliation tool (PRD v1.2)

The rate limits reshape the traversal maths against the Section 11 performance target (5,000 items in under 2 minutes):

- `folders.index` (list children — the traversal workhorse) is **100/min per account_user**. At page_size=100 that's a hard ceiling of ~10,000 items per minute in the best case, but deep folder trees mean one call per folder, not per 100 items. A library with hundreds of folders will burn the 100/min budget on tree-walking alone.
- `metadata.show` is also **100/min** and is **per file** — reading metadata individually for 5,000 items would take 50 minutes. The tool must avoid per-file metadata calls. Verify during the Section 12.0 build gate whether metadata values can be returned via an `include` on `folders.index`, or whether an alternative bulk-read path exists; if not, the 2-minute target in Section 11 is not achievable at 5,000 items and the PRD needs amending.
- `metadata_fields.metadata_field_definitions_index` (100/min) is a one-off call per run to resolve field_definition_ids for `job_number`, `partner_brand`, etc.
- The SDK's built-in retries (408/429/5xx, exponential backoff) plus `x-ratelimit-remaining` header access via `.with_raw_response` cover the Section 11 rate-limit requirement without hand-rolling.
- `metadata.bulk_update` (10/min, multi-file) is the natural engine for the Section 16 future backfill tool.
