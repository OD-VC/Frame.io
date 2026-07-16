# Custom Actions

**Source:** https://next.developer.frame.io/platform/docs/guides/custom-actions
**Captured:** 16 July 2026

Frame.io Actions provide quick access to common media operations like downloading, renaming, and duplicating items — and also allow integrations with third-party tools and services to be surfaced directly within the Frame.io UI.

## About Actions

Custom Actions let developers configure and manage their own Actions in Frame.io V4. Leveraging the same underlying event system as Webhooks, they connect assets to external tools directly from the Frame.io Account.

Actions can be executed by any user that is a Member of the Frame.io Workspace the Action is enabled in. On execution, Frame.io sends a payload to a URL you provide. The receiving application responds with an HTTP status code to acknowledge receipt, or with a custom callback that renders additional UI (forms) in Frame.io. The receiver can be your own hosted service or a low-code/no-code IPaaS tool like Workfront Fusion or Zapier.

By chaining Actions, Forms, and Messages, you can program user-triggered multi-step workflows in Frame.io with business logic from an external system.

## Actions Improvements in V4

- **New field types**: previously text and single-select only; V4 adds multi-select, text area, and boolean (radio button).
- **Link field**: 1-click-to-copy experience for URLs.
- **Dynamic modals**: the Action's modal resizes to fit the form, with scrollable modals when needed.
- **Multi-asset**: target up to 100 assets in one request.
- **Cross-type triggers** (NEW): Actions can be triggered across a combination of files, folders, and version stacks.
- A feedback form is surfaced in the settings page on Web.

## Migrated Actions

### Action Status

Upon Account migration to V4, all custom Actions created in earlier versions have a status of `null` and are **automatically disabled** — update them to use the V4 API before enabling, as any not updated will fail. Identify these on the Actions Settings page ("Status" column) or via the API `is_active` field.

### Actionable Resources: Files, Folders & Version Stacks

Because V4 separates asset types into distinct resources, interpret the resource ID in the payload accordingly:

- **File**: the ID is the specific File the Action was executed on.
- **Folder**: the ID is the Folder itself — use it to interact with the Folder resource, or fetch its children to process the assets within.
- **Version Stack**: the payload contains the ID of the **Head Asset** — the top-most File in the Stack, which is what the Frame.io UI displays.

## Configuration

A Custom Action requires:

| Field name | Description |
|---|---|
| Name | Shown in the menu of available Custom Actions in Frame.io. |
| Description | What the Action does, for reference (not shown in the web app). |
| Event | Internal event key to differentiate between standard webhook events and your own. |
| URL | Where to deliver events. |
| Workspace | The Workspace that will use the Custom Action. |

**Account Admin permissions are required to create Custom Actions for a Workspace.**

### Multi-asset configuration

Multi-asset support is configuration-driven and must be explicitly enabled from the Action's configuration modal on Web, either at creation or when updating. When enabled, the payload format switches immediately — the legacy (single `resource`) and multi-asset (`resources` list) payloads are mutually exclusive.

## Payload From Frame.io

When the user clicks your Custom Action, a payload is sent to your URL. Use it to identify: which Action was clicked, which resource(s), which user, which event type, which account, workspace, and project.

**Multi-asset payload** (`resources` list, up to 100 assets):

```json
POST /your/url
{
  "account_id": "1a94720e-f7f5-4c41-ab62-d11eebe3d504",
  "action_id": "0aeb9feb-f8eb-4100-a8c2-b39b66d354ab",
  "data": {
      "description": "Pretty cool video.",
      "title": "Hey there!"
  },
  "interaction_id": "985559de-865a-40e5-a687-2bbed4497eaa",
  "project": { "id": "3e34e7cb-5c21-49f5-8ca9-a1419584c2ea" },
  "resources": [
      { "id": "fe41c5a8-1b8d-417d-a7df-0b88bc19b476", "type": "file" },
      { "id": "fe81fb2b-1316-4a76-9cf6-0630f474fc39", "type": "file" }
  ],
  "type": "some.event",
  "user": { "id": "68093c1c-4b05-41ce-a3c9-e64d195b1935" },
  "workspace": { "id": "629086c0-f6aa-4d63-a284-f39bcd415b9f" }
}
```

**Legacy payload** (single `resource` object):

```json
POST /your/url
{
    "account_id": "1a94720e-f7f5-4c41-ab62-d11eebe3d504",
    "action_id": "0e38b93a-9f10-4bc7-90bc-bd07a16e510a",
    "data": {
        "description": "Wow look at this.",
        "title": "Hey there!!"
    },
    "interaction_id": "dff6d369-7150-41f9-8e6f-4f0895f6b416",
    "project": { "id": "3e34e7cb-5c21-49f5-8ca9-a1419584c2ea" },
    "resource": { "id": "fe81fb2b-1316-4a76-9cf6-0630f474fc39", "type": "file" },
    "type": "some.event",
    "user": { "id": "68093c1c-4b05-41ce-a3c9-e64d195b1935" },
    "workspace": { "id": "629086c0-f6aa-4d63-a284-f39bcd415b9f" }
}
```

### Migrating from the Legacy Payload

The legacy payload is planned for deprecation; migrate to the new payload:

1. Replace usage of the singular `resource` object with the `resources` list.
2. Update code to iterate over the `resources` list.
3. Enable the multi-asset flag in Actions configuration.

Payload field reference:

| Field name | Description |
|---|---|
| `account_id` | The unique Account ID of the Action. |
| `action_id` | The unique ID of the Action. |
| `interaction_id` | Unique identifier generated by Frame.io to track your transaction across multiple requests (chained Message or Form Callbacks). Remains the same throughout every sequence of the Action. |
| `project_id` | The unique Project ID of the Action. |
| `resource.id` | The ID of the resource from which the Action was triggered. |
| `resource.type` | The type of resource from which the Action was triggered. |
| `type` | The name provided in the `event` field when configuring the Action. |
| `user.id` | The ID of the user who triggered the Action. |
| `workspace.id` | The ID of the Workspace using the Action. |
| `data` | Key-value pairs containing form field names and values selected by the user. |

## Interactions, Retries and Timeouts

The `interaction_id` tracks the interaction as it evolves. If you don't need to respond to the user, return a 200 status code — though including a success message or error alert is recommended.

**Frame.io expects a response in less than 10 seconds** and retries up to 5 times while waiting for a successful response. Ideally, respond immediately and run asynchronous work after the trigger.

## Create a Message Callback

Return a JSON object in your HTTP response describing a message shown to the initiating user in the Frame.io UI:

```json
{
  "title": "Success!",
  "description": "The thing worked! Nice."
}
```

## Create a Form Callback

To collect more info before starting your process, describe a Form in your response; the user fills it out and submits it back to you:

```json
{
  "title": "Need some more info!",
  "description": "Getting ready to submit this file!",
  "fields": [
    {
      "type": "text",
      "label": "Title",
      "name": "title",
      "value": "MyVideo.mp4"
    },
    {
      "type": "select",
      "label": "Captions",
      "name": "captions",
      "options": [
        { "name": "Off", "value": "off" },
        { "name": "On", "value": "on" }
      ]
    }
  ]
}
```

On form submission, you receive an event at the same URL as the initial POST:

```json
POST /your/url
{
  "type": "your-specified-event-name",
  "interaction_id": "the-same-id-as-before",
  "action_id": "unique-id-for-this-custom-action",
  "data": {
    "title": "MyVideo.mp4",
    "captions": "off"
  }
}
```

All custom form fields appear in the `data` section. Use `interaction_id` to map the initial request to the new form data. Respond with a message, or chain another form.

## Form Details

Forms support `title` and `description` attributes rendered at the top. Each form field accepts these base attributes:

- **type** — which data type/UI component to render
- **label** — header above the field in the UI
- **name** — key by which the field is identified in the subsequent payload
- **value** — value with which to pre-populate the field

## Supported Field Types

**Text field:**

```json
{ "type": "text", "label": "Title", "name": "title", "value": "MyVideo.mp4" }
```

**Text area:**

```json
{ "type": "textarea", "label": "Description", "name": "description", "value": "This video is really, really popular." }
```

**Select list** (requires an `options` list with human-readable `name` and machine-parseable `value`):

```json
{
  "type": "select",
  "label": "Captions",
  "name": "captions",
  "value": "off",
  "options": [
    { "name": "Off", "value": "off" },
    { "name": "On", "value": "on" }
  ]
}
```

**Checkbox:**

```json
{ "type": "boolean", "name": "enabled", "label": "Enabled", "value": "false" }
```

**Link:**

```json
{ "type": "link", "name": "videoLink", "label": "Video Link", "value": "https://www.youtube.com/watch?v=XtX1zv9CEVc" }
```

## The Frame.io Permissions Model

Custom Actions belong to a Workspace, not to any specific user:

- Any Admin can create a Custom Action on a Workspace.
- Any Admin can modify or delete a Custom Action.
- Once modified, all users immediately see the result of the change.

## Security and Verification

All Custom Actions have a non-configurable signing key generated at creation, used to verify the request originates from Frame.io. Included in the POST request:

| Name | Description |
|---|---|
| `X-Frameio-Request-Timestamp` | The time your Custom Action was triggered. |
| `X-Frameio-Signature` | The computed signature. |

The timestamp is the time the request was signed leaving Frame.io's network — verify it's within 5 minutes of local time to prevent replay attacks. The signature is an HMAC SHA-256 hash using the signing key provided at creation.

Verification: extract the signature from headers; build the message `v0:timestamp:body`; compute HMAC SHA256 with your signing secret; compare (the provided signature is prefixed `v0=` — add this prefix to yours).

```python
import hmac
import hashlib

def verify_signature(curr_time, req_time, signature, body, secret):
    """
    Verify webhook/custom action signature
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

## Feedback

Frame.io invites questions, ideas, and use-cases via the [Developer Forum](https://forum.frame.io/).

---

**Note (from the migration guide):** the custom actions API endpoints currently sit in the experimental API and require the header `api-version: experimental` — the PRD's Section 15 risk about experimental endpoints applies here.
