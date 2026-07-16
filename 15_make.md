# Automate Your Frame.io Workflows with Make

**Source:** https://next.developer.frame.io/platform/docs/guides/make
**Captured:** 16 July 2026

Make is a no-code automation platform that connects your apps and services. It uses a visual interface where you build workflows called scenarios by sequencing different modules.

Every scenario has a trigger (like "new Project created in Frame.io") and actions that follow (like "add a row to Google Sheets"). You connect these modules visually to define what happens and in what order.

## Why Connect Frame.io to Make?

Make extends Frame.io across your entire workflow: sync files to storage, update project management tools, generate reports, notify your team, or build custom workflows based on Frame.io activity.

**Automation ideas:**

- Auto-create Frame.io Projects when a client submits an intake form
- Post to Slack when comments are added to a video in Frame.io
- Update a Google Sheet when a new Frame.io Project is created

For a full list of available Frame.io modules (26 at capture time), see [Make.com's Frame.io integration page](https://www.make.com/en/integrations/frame-io).

## What You Need

- **A Frame.io account** ([subscription info](https://frame.io/pricing))
- **A Make account** (free tier available)

## Module Types

Make has four types of modules:

- **Triggers** watch for changes in a service and bring them into Make. **One trigger module per scenario.** Set how often it runs via **Schedule settings** in the scenario toolbar. Make recommends starting scenarios with a trigger module.
- **Search modules** retrieve specific data from a service; add as many as needed anywhere. Most searches return up to 3,200 objects per run. Two kinds: **Search modules** (filter/query — Search Records, Search Rows) and **List modules** (retrieve all data without filtering — List Projects, List Sheets).
- **Action modules** process retrieved data; add as many as needed, anywhere. Types: GET, CREATE, UPDATE, DELETE.
- **Universal modules** (usually **Make an API Call**) let you make custom API calls when no pre-built module exists; add as many as needed, anywhere.

## Trigger Types

- **Polling triggers** check the service for new data on a schedule ("Watch Records", "Watch Rows"). When the scenario runs, Make asks the service if anything's new.
- **Instant triggers** use webhooks — the service pings Make immediately and the scenario runs right away. Identified by the lightning icon and "Instant" tag.

**Frame.io's Watch Events module is an instant trigger**, so scenarios built on it run in real time.

More detail in [Make's Help Center](https://help.make.com/types-of-modules).

## The Make Interface

The dashboard shows all scenarios — monitor active scenarios, performance, and credit usage. Click **Create scenario** to open the builder.

### Adding applications + modules

Click the plus button in the centre of the builder, search for the app (Frame.io, Google Sheets), select the module (Watch Events, Add a Row). Drag and drop modules to connect them.

### Managing + reconnecting apps

The left sidebar gives access to scenarios, connections, webhooks, and other features. To reconnect Frame.io or any app: **Connections** in the sidebar → **Reauthorize** next to the app.

### Testing

Click **Run once** in the toolbar. Operation bubbles appear above each module showing how many operations ran; click a bubble to see input and output data for that step.

**Testing with existing data:** triggers only process new events by default. Click the dropdown arrow next to **Run once** to rerun data from an earlier received webhook event.

---

## Building Your First Scenario: Log New Projects to Google Sheets

Before starting, create a Google Sheet with column headers: **Event Type**, **Resource ID**, **Workspace ID**, **User ID** (called "Frame Projects" in this example).

**1. Add the Frame.io trigger.** Click the plus sign, search "Frame.io", select **Watch Events**. This creates a webhook that triggers on specific Frame.io events.

Connecting Frame.io:

- Click **Add** next to the connection field
- Keep or rename the default connection name
- Log in to your Adobe account and authorise Make
- Once connected, your available Frame.io accounts and workspaces appear in the dropdowns

Configure the webhook:

- Select your account and the workspace to watch
- Under events, choose **Project Created** (supported events are the same set as the [webhooks documentation](https://next.developer.frame.io/platform/docs/guides/webhooks))
- Name your webhook, save

**2. Add the Google Sheets action.** Click the plus sign, select Google Sheets, click **Add a Row**.

Connect Google Sheets:

- Click **Add** to create a new connection
- **Sign in with Google** and authorise Make
- Select the sheet/tab name ("Frame Projects")

Map the data — click into each field and select the corresponding Frame.io trigger data:

- **Event Type** → Frame.io Event Type
- **Resource ID** → Frame.io Resource
- **Workspace ID** → Frame.io Workspace ID
- **User ID** → Frame.io User ID

**3. Test and activate.** Click **Run once**, then create a new project in the selected Frame.io workspace — a new row should appear in the spreadsheet. Flip the toggle to **Active** to go live.

Questions or issues: [Community Forum](https://forum.frame.io/).

---

**Note for the reconciliation tool:** Make's Watch Events instant trigger rides the same V4 webhook events as 11_webhooks.md, including `metadata.value.updated`. Of the no-code options, Make is the more capable stopgap for Section 16 ambitions — its Universal "Make an API Call" module could even do the follow-up metadata lookup that the bare webhook payload (resource IDs only) can't provide.
