# V4 Webhooks

**Source:** https://next.developer.frame.io/platform/docs/guides/webhooks
**Captured:** 16 July 2026

## What's a Webhook?

A **webhook** is a push-style HTTP callback that Frame.io fires **as soon as something interesting happens** in your account (e.g., a new file finishes transcoding, a comment is added, a project is created). Instead of polling the API, you supply a public HTTPS URL; Frame.io sends a JSON payload to that URL in real time. For background see [docs.webhook.site](https://docs.webhook.site/).

## Endpoint Overview

| Operation | Endpoint | Details |
|---|---|---|
| **Create** a webhook | POST `/v4/accounts/{account_id}/workspaces/{workspace_id}/webhooks` | Body with `name`, `url`, `events[]` |
| **List** all webhooks for a workspace | GET `/v4/accounts/{account_id}/workspaces/{workspace_id}/webhooks` | Supports pagination |
| **Show** one webhook | GET `/v4/webhooks/{webhook_id}` | Returns signing secret only at creation time |
| **Update** a webhook | PATCH `/v4/webhooks/{webhook_id}` | Change `url`, `events`, or `is_active` |
| **Delete** a webhook | DELETE `/v4/webhooks/{webhook_id}` | Immediately stops deliveries |

**Authentication** — all V4 endpoints require an OAuth 2.0 access token obtained through the Adobe Developer Console. Legacy developer tokens and JWTs are **not** accepted.

## Changes and Updates in Frame V4

Webhooks created in Legacy transfer to V4 with the following changes:

1. **Payload Structure**: Account ID added to the payload.
2. **Endpoint Changes**: `team_id` is no longer in the JSON payload; it's now a path parameter: `https://api.frame.io/v4/accounts/:account_id/workspaces/:workspace_id/webhooks`.
3. **API Integration**: existing code that makes subsequent Frame.io API calls for enrichment/look-up requires updating for the new API structure, endpoints, and authentication.
4. **Event Types**: Asset webhooks split into separate File and Folder events — legacy webhooks with asset events need updating.

**Webhook status after migration** — when your account migrates to V4, existing webhooks from previous versions are **automatically disabled** so you can modify endpoints and integration logic first. Webhooks not updated for V4 compatibility will encounter errors if enabled without modification. Check the `is_active` field via API or your [webhook settings](https://next.frame.io/settings/webhooks) before re-enabling.

## Webhook Event Subscriptions

Choose as few or as many events as you like; the experience is better if you subscribe to fewer events, splitting webhooks logically with different names and endpoints so your receiving end does less filtering and routing.

**Event scope** — all events are scoped to the Workspace provided at webhook creation. Events are sent for actions taken in all projects in that Workspace.

### Projects

| Event | Description |
|---|---|
| `project.created` | A new Project has been created |
| `project.updated` | A Project's settings have been updated |
| `project.deleted` | A Project has been deleted |

### Files

| Event | Description |
|---|---|
| `file.created` | A File has been created. **Triggers before the file finishes uploading** — if your handler needs the complete file, listen for `file.upload.completed` instead |
| `file.ready` | All transcodes have completed, after a file has been uploaded and processed |
| `file.updated` | A File's name or other information has changed |
| `file.deleted` | A File has been deleted (manually or otherwise) |
| `file.upload.completed` | A File has been uploaded |
| `file.versioned` | A File version has been created |

### Folders

| Event | Description |
|---|---|
| `folder.created` | A new Folder has been created |
| `folder.updated` | A Folder's settings have been updated |
| `folder.deleted` | A Folder has been deleted |

### Comments

| Event | Description |
|---|---|
| `comment.created` | A new comment or reply has been created |
| `comment.updated` | A comment has been updated |
| `comment.deleted` | A comment has been deleted |
| `comment.completed` | A comment has been marked as completed |
| `comment.uncompleted` | A comment has been marked as uncompleted |

### Metadata

| Event | Description |
|---|---|
| `metadata.value.updated` | Metadata fields updated for an asset |

### Collections

| Event | Description |
|---|---|
| `collection.created` | A new Collection has been created |
| `collection.updated` | A Collection has been updated |
| `collection.deleted` | A Collection has been deleted |

### Custom Fields

| Event | Description |
|---|---|
| `customfield.created` | A new custom field has been created |
| `customfield.updated` | A custom field has been updated |
| `customfield.deleted` | A custom field has been deleted |

### Shares

| Event | Description |
|---|---|
| `share.created` | A new Share has been created |
| `share.updated` | A Share has been updated |
| `share.deleted` | A Share has been deleted |
| `share.viewed` | A Share has been viewed |

## Webhook Message Payload

All payloads contain a `type` field (the event) and a `resource` object with the `type` and `id` of the related Frame.io resource.

### Example Payload

```json
{
  "account": {
    "id": "6f70f1bd-7e89-4a7e-b4d3-7e576585a181"
  },
  "project": {
    "id": "7e46e495-4444-4555-8649-bee4d391a997"
  },
  "resource": {
    "id": "d3075547-4e64-45f0-ad12-d075660eddd2",
    "type": "file"
  },
  "type": "file.ready",
  "user": {
    "id": "56556a3f-859f-4b38-b6c6-e8625b5da8a5"
  },
  "workspace": {
    "id": "378fcbf7-6f88-4224-8139-6a743ed940b2"
  }
}
```

`workspace`, `project`, and `user` objects are included to reduce API calls by filtering incoming events or looking up cached data locally.

**No additional information beyond the resource ID is included about the subscribed resource.** If your application requires additional context, make an API call to look up more information about the referenced resources.

## Security

All webhooks have a non-configurable signing key used to verify the request originates from Frame.io.

The webhook create response includes the signing secret specific to that webhook. **This secret is only provided in the initial create response** — store it safely in secrets storage or environment variables.

### Verifying Webhook Signatures

Verification guards against man-in-the-middle and replay attacks. Included with each POST request:

| Header Name | Description | Example |
|---|---|---|
| `X-Frameio-Request-Timestamp` | The timestamp the request was sent | `1604004499` |
| `X-Frameio-Signature` | The computed webhook signature | `v0=a77ce6856e609c884575c2fd211d07a9ad1c3f72e19c06ff710e8f086ffca883` |
| `user-agent: "Frame.io V4 API"` | User agent header for V4 | |
| `user-agent: "Frame.io Legacy API"` | User agent header for Legacy | |

```python
import hmac
import hashlib

def verify_signature(curr_time, req_time, signature, body, secret):
    """
    Verify Webhook signature
    :Args:
        curr_time (float): Current epoch time
        req_time (float): Request epoch time
        signature (str): Signature provided by the Frame.io API for the given request
        body (str): Webhook body from the received POST
        secret (str): The secret for this Webhook that you saved when you first created it
    """
    if int(curr_time) - int(req_time) < 500:
        message = 'v0:{}:{}'.format(req_time, body)
        calculated_signature = 'v0={}'.format(hmac.new(
            bytes(secret, 'latin-1'),
            msg=bytes(message, 'latin-1'),
            digestmod=hashlib.sha256).hexdigest())
        if calculated_signature == signature:
            return True
    return False
```

**The timestamp** is Frame.io's system time when the outbound webhook is sent — use it to prevent replay attacks. Verify it is within 5 minutes of local time.

**The signature** is an HMAC SHA256 hash using the signing key provided when the webhook is first created.

Verification steps:

1. Extract the signature from the HTTP headers.
2. Create a message to sign: `v0:timestamp:body`.
3. Compute the HMAC SHA256 signature using your signing secret.
4. Compare your computed signature with the provided one.

The provided signature is prefixed with `v0=` (currently the only signing version). Prepend this prefix to your computed signature before comparing.

## Retries and Logging

- Five total attempts (initial + 4 retries)
- Exponential back-off starting at 15s (+ jitter)
- A non-2xx status or >5 second timeout triggers the retry

Frame.io keeps a **failure log** with: `webhook_id`, `account_id`, `event_type`, `resource_id`, `user_id`.

## Webhook Tutorial

1. **Set up the receiving end first** (so you know your URL). [webhook.site](https://webhook.site/) spins up a single-use receiver for inspecting payloads; a unique endpoint is created when you navigate there.
2. **Choose events.** Example payload subscribing to `file.created` only:

```json
{
    "data": {
        "name": "asset.created sample webhook",
        "events": ["file.created"],
        "url": "https://webhook.site/c05f2216-9558-4816-bc09-f77ee7b9de40"
    }
}
```

3. **Create the webhook resource** (e.g. via Postman) supplying the webhook.site endpoint in the payload.
4. **Test** by triggering the action — for `file.created`, upload a new asset into any Project within the corresponding Account and Workspace.

## Additional Resources

- **Ngrok** — secure tunnels from your local environment for receiving webhooks during development.
- **Hookdeck** — an event gateway for reliable webhook handling: filtering, queuing, retrying.
- **Webhook.site** — capture and inspect HTTP requests sent to auto-generated URLs.
- **Val.town** — write, test, and deploy small JavaScript/Python webhook handlers from the browser.

---

**Note for the reconciliation tool:** `metadata.value.updated` is the event the PRD's Section 16 webhook enhancement would build on. Worth knowing now: events are workspace-scoped, payloads carry only resource IDs (a follow-up API call is needed for the actual metadata values), and the signing secret is shown once at creation.
