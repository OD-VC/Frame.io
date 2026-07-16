# Introduction to Zapier

**Source:** https://next.developer.frame.io/platform/docs/guides/zapier
**Captured:** 16 July 2026

Transform your Frame.io workflows with simple, no-code automation set up in minutes with no technical expertise required.

## What is Zapier?

Zapier connects apps automatically through "if this, then that" rules called [Zaps](https://help.zapier.com/hc/en-us/articles/8496309697421-What-is-a-Zap). Example: "When a new video is uploaded to Frame.io, automatically create a share link to send to my team." Over [7,000+ apps](https://zapier.com/apps) are available.

## Why Use Frame.io with Zapier?

Frame.io's [Zapier integration](https://zapier.com/apps/frameio-v4/integrations) automates file workflows instead of manually checking for uploads, copying links, or sending status updates.

Popular automation examples:

- **New upload notifications**: notify your team in Slack when someone uploads a new video
- **Project management sync**: create tasks in Airtable when new Frame.io projects are created
- **Client communication**: send email updates when a client's review is ready
- **File organisation**: automatically save approved assets to Google Drive or Dropbox
- **Status tracking**: update project status in your CRM when comments are resolved

## Setting Up Zapier

1. Sign up for a [free Zapier account](https://zapier.com/apps/frameio-v4/integrations).
2. Log into Zapier, create a Zap, and add the Frame.io app. You'll be prompted to connect Zapier with your Frame.io account.
3. Browse [Zapier's examples and templates](https://zapier.com/apps/frameio-v4/integrations); feature requests go via the [community forum](https://forum.frame.io/).
4. [Become a Frame.io partner](https://frame.io/integrations) if your company's software should be directly integrated into Frame.io without Zapier middleware.

## Quick Start with Templates

Pre-built templates provide ready-made workflows to customise. Popular examples:

- [Create Frame.io projects from new monday.com items](https://zapier.com/apps/frameio-v4/integrations/monday/255666675/create-frameio-projects-from-new-mondaycom-items-in-a-board)
- [Upload approved Frame.io videos to YouTube](https://zapier.com/apps/frameio-v4/integrations/youtube/255666695/upload-newly-approved-frameio-videos-to-youtube)
- [Create Slack channels for new Frame.io projects](https://zapier.com/apps/frameio-v4/integrations/slack/255666678/create-slack-channels-for-new-frameio-projects)

Using templates: choose one matching your workflow; go straight to configuration (setup is done per the template); input account credentials, workspace/project names, folder locations; run a test (webhook-based triggers may show sample data replaced by real data once live); publish.

## Available Triggers and Actions

### Triggers (webhook-based)

- **File Created** — a file is first created
- **File Ready** — file processing is complete
- **File Upload Completed** — file upload finishes
- **Comment Created** — a new comment is added
- **Comment Updated** — a comment is modified
- **Comment Completed** — a comment is resolved
- **Project Created** — a new Project is created
- **Metadata Value Updated** — custom metadata field values change

### Actions

- **Create Folder** — new folder in a Project
- **Upload File From URL** — upload from a publicly available URL
- **Create Comment** / **Update Comment**
- **Create Workspace** — new Workspace in an Account
- **Create Share** — new share link
- **Show Comment** — get comment details
- **Find Project** — search Projects by name
- **Show File** — retrieve detailed file information
- **Show Project Details** — comprehensive Project details

## Frame.io Resource Fields in Zapier

### File Fields

File URLs are secure and direct links to Frame.io's asset storage. When choosing between "File Attachment" and "File Attachment (URL)" in other apps, choose the URL option — it generally supports larger files and more file types.

Key fields: `Original Download URL`, `High Quality Download URL`, `Thumbnail Download URL`, `File Name`, `File Type Category` ("video", "image", "audio", "document", "other"), `Creator Name` / `Creator Email`, `Project Name` / `Project ID`.

### Comment Fields

`Comment Text`, `Comment Author Name` / `Comment Author Email`, `Timestamp` (frame number for time-based comments on videos), `File ID`, `Project Name` / `Project ID`.

### Project Fields

`Project Name` / `Project ID`, `Root Folder ID`, `Storage Usage` (bytes), `View URL`, `Workspace ID` / `Account ID`.

## Building Custom Zaps

Create → New Zap; choose the trigger (Frame.io or any other integration); add and configure actions. Zaps can be shared with team members for consistent workflows across the organisation.

## Migrating from Legacy to V4

**Existing users**: legacy Zaps only work with the legacy version of Frame.io. Once your account is upgraded to V4, **rebuild your integrations** using the Frame.io V4 Zapier integration.

**New users**: always choose the **Frame.io V4** integration — the current, actively maintained version.

### Key Terminology Changes

| Legacy Term | V4 Term |
|---|---|
| "Asset" | "File" or "File & Folder" |
| "Asset Created" | "File Created" |
| "Asset Ready" | "File Ready" |
| "Asset Upload Completed" | "File Upload Completed" |

## Tips for Success

- Begin with a template to get familiar with how Frame.io and Zapier work together.
- Always test Zaps before publishing, especially with file uploads or webhooks.
- Use Frame.io's comprehensive data fields for more intelligent automations.
- Consider how workflows will perform as team and project volume grows.

## Need More Help?

Feature parity between Legacy and V4 is the goal — report gaps via the [Community Forum](https://forum.frame.io/) or the support team in the Frame.io app, describing the workflow, any errors, and whether it worked in the legacy version.

---

**Note:** the earlier-captured FAQ (17_faq.md) states the *legacy* Zapier integration does not work with V4; this page documents the dedicated **Frame.io V4** Zapier app that replaces it. The **Metadata Value Updated** trigger is a plausible no-code stopgap for parts of the PRD's Section 16 ambitions (e.g. logging metadata changes to a sheet) without building the webhook service.
