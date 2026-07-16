# Frame.io Content Library Reconciliation Tool
**Product Requirements Document**

**Version:** 1.2
**Status:** Draft
**Date:** July 2026

## 1. Overview

This document sets out the requirements for a script and supporting process that compares the contents of a Frame.io content library with an internal job list.

The tool will show:

- which jobs are present in both systems
- which jobs are missing from Frame.io
- which items exist in Frame.io but do not appear in the job list
- which records have metadata that does not line up

The script must work with the current folder structure in Frame.io and the current job list format. It must not rely on filename guessing, and it must not require anyone to check assets one by one.

## 2. Background

The Frame.io library is arranged by partner brand, with year folders underneath. The internal job list is arranged by job number. Because those two structures do not line up, checking coverage is slow and unreliable.

Some partner brands appear in some years but not others, so a folder-based review cannot distinguish content that is genuinely missing from content that was never expected for that year.

A previous method used filenames to identify jobs and export them into a spreadsheet. It worked in some cases, but naming was not consistent enough. If a name was slightly off, the asset could not be matched with confidence.

The preferred approach uses Frame.io metadata as the identifier layer. If `job_number` and `partner_brand` are stored as custom metadata fields, the script can read those values directly and compare them against the job list reliably.

**Platform note.** Custom metadata fields are a Frame.io V4 feature. They do not exist in the legacy (V2) product, and the legacy V2 API cannot read them. This tool therefore requires a provisioned Frame.io V4 account and the V4 API. Section 11 covers the detail, and Section 12.0 defines a validation step that must pass before build starts.

## 3. Goal

We aim to remove manual, asset-by-asset library checking and replace it with a single repeatable audit. The script compares Frame.io metadata against a job list export and produces one Excel workbook with four tabs:

1. Matched
2. Missing from Frame.io
3. Missing from job list
4. Metadata mismatches

The workbook makes clear what is correct, what is missing and what needs fixing.

**First-run expectation.** Because metadata entry has historically been inconsistent, the first run will place a large share of the library in the Metadata mismatches tab as items with missing `job_number` or `partner_brand`. That output is not a failure. On the first run, the Metadata mismatches tab acts as the backfill worklist. The tool only becomes a true reconciliation report once backfill has reduced that tab to genuine exceptions.

## 4. Objectives

The script will:

- identify jobs in the job list that should exist in Frame.io but do not
- identify Frame.io items with a job number that does not appear in the job list
- identify mismatches in partner brand, Global brand or year
- summarise Frame.io content at job level rather than file level
- produce a workbook that a non-technical user can review
- surface untagged and mistagged items so the team can backfill metadata

## 5. Out of Scope

The first version will not:

- change the existing Frame.io folder structure
- change the structure of the job list
- rename, move or delete Frame.io assets
- write metadata back to Frame.io or the job list
- enforce metadata completion during upload
- run as a live webhook-based service

These may be considered later. They are not part of the first release.

## 6. Users

The main users are:

- content library owners
- operations and production teams
- anyone responsible for confirming that delivered content has been logged properly

The user does not need to read code or use the API directly to act on the output.

User stories:

- As a content library owner, I want to see which delivered jobs have no matching content in Frame.io so that I can chase the missing deliverables.
- As a production team member, I want to see which Frame.io items carry a job number the job list does not recognise so that I can correct the logging at source.
- As a library owner, I want a list of items with missing or incorrect metadata so that I can backfill tagging in priority order.

## 7. Inputs

The script compares two sources.

### 7.1 Frame.io

The script reads files from the Frame.io V4 API and inspects the account-level custom metadata fields attached to them.

Minimum fields expected:

| Field | Required | Purpose |
|---|---|---|
| `job_number` | Yes | Main matching key |
| `partner_brand` | Yes | Validation field |
| `internal_global_brand` | Recommended | Validation field |
| `year` | Recommended | Validation field and reporting |

These fields must be configured as account-level custom fields in Frame.io so that a single field definition applies across all projects. Project-scoped fields with the same name are not equivalent and will not be read reliably.

### 7.2 Job list export

The user provides the job list as CSV or XLSX.

Minimum expected columns:

| Column | Required | Purpose |
|---|---|---|
| `job_number` | Yes | Main matching key |
| `partner_brand` | Yes | Compared with Frame.io metadata |
| `internal_global_brand` | Recommended | Compared with Frame.io metadata |
| `year` | Recommended | Compared with Frame.io metadata |
| `status` | Recommended | Decides which jobs are in scope |

The script applies a configurable status filter so only relevant jobs are checked. For example, jobs marked Delivered, Completed or Archived may be included, while In Progress or Cancelled may be excluded.

If the job list export contains more than one row with the same `job_number`, the script flags the duplicate rows in the console summary and uses the first occurrence for matching. Duplicate job numbers in the source system should be investigated separately.

## 8. Matching approach

### 8.1 Primary key

`job_number` is the primary key for matching the two systems. It is the sole decision point for whether a match exists. The other fields confirm the match and highlight anything that looks wrong.

### 8.2 Comparison level

The comparison happens at **job level**, not individual asset level.

For this purpose, an "item" is defined as follows:

- A standalone **File** counts as one item.
- A **Version Stack** counts as one item, regardless of how many versions it contains. The script reads metadata from the stack's current (latest) version.
- **Folders** are containers, not items. The script records folder paths for reference but does not count them.

The script traverses every project in the configured workspace, from the project root down through all folders.

If several Frame.io items share the same `job_number`, the script groups them into a single job-level summary. That summary includes:

- number of matching items
- folder paths
- asset names if needed later

If items sharing a `job_number` sit under different partner brand folders, the paths column will make that visible; the metadata comparison, not the folder location, determines the match result.

### 8.3 Match rules

| Condition | Result |
|---|---|
| `job_number` exists in both sources and validation fields match | Matched |
| `job_number` exists in job list only | Missing from Frame.io |
| `job_number` exists in Frame.io only | Missing from job list |
| `job_number` exists in both but one or more validation fields differ | Metadata mismatches |
| Frame.io item is missing key metadata such as `job_number` or `partner_brand` | Metadata mismatches |

Items with no `job_number` cannot be grouped by job. The script lists each such item individually on the Metadata mismatches tab, identified by its folder path, so the user can locate and tag it.

## 9. Normalisation rules

The script normalises values before comparing them so small formatting differences do not create false mismatches.

Normalisation includes:

- trimming leading and trailing spaces
- comparing text in a consistent case
- handling simple punctuation differences in brand names where sensible
- normalising job number format if required, for example removing known prefixes or leading zeros
- applying a configurable alias table for known brand variations

Examples of alias handling:

- `NIKE`, `Nike`, `Nike Inc`
- `M&S`, `Marks and Spencer`

The script preserves the original values for display in the workbook and uses the cleaned values for comparison only.

## 10. Output workbook

The script produces one Excel workbook in `.xlsx` format.

Filename format:

`frameio_reconciliation_YYYY-MM-DD.xlsx`

The workbook contains the following four tabs.

### 10.1 Tab: Matched

Jobs found in both systems where the metadata lines up correctly.

| Column | Description |
|---|---|
| `job_number` | Matched job number |
| `job_list_partner_brand` | Partner brand from job list |
| `frame_partner_brand` | Partner brand from Frame.io |
| `job_list_global_brand` | Global brand from job list |
| `frame_global_brand` | Global brand from Frame.io |
| `job_list_year` | Year from job list |
| `frame_year` | Year from Frame.io |
| `frame_item_count` | Number of Frame.io items for the job |
| `frame_paths` | Path or paths of matching items |
| `status` | Job status from job list |

### 10.2 Tab: Missing from Frame.io

Jobs that appear in the filtered job list but have no match in Frame.io.

| Column | Description |
|---|---|
| `job_number` | Job number from job list |
| `partner_brand` | Partner brand from job list |
| `internal_global_brand` | Global brand from job list |
| `year` | Year from job list |
| `job_status` | Status from job list |
| `issue` | Standard message explaining the gap |

Standard issue text:

`Job exists in job list but no matching Frame.io item found`

### 10.3 Tab: Missing from job list

Frame.io items with a job number that does not appear in the job list.

| Column | Description |
|---|---|
| `job_number` | Job number from Frame.io |
| `frame_partner_brand` | Partner brand from Frame.io |
| `frame_global_brand` | Global brand from Frame.io |
| `frame_year` | Year from Frame.io |
| `frame_item_count` | Number of Frame.io items with that job number |
| `frame_paths` | Path or paths of the items |
| `issue` | Standard message explaining the gap |

Standard issue text:

`Frame.io item has no matching job in job list`

### 10.4 Tab: Metadata mismatches

Jobs where the `job_number` matches but one or more metadata fields do not, plus individual Frame.io items with missing required metadata.

| Column | Description |
|---|---|
| `job_number` | Job number being checked, blank if missing |
| `job_list_partner_brand` | Partner brand from job list |
| `frame_partner_brand` | Partner brand from Frame.io |
| `job_list_global_brand` | Global brand from job list |
| `frame_global_brand` | Global brand from Frame.io |
| `job_list_year` | Year from job list |
| `frame_year` | Year from Frame.io |
| `mismatch_type` | Field or fields that do not match |
| `frame_paths` | Path or paths of the related Frame.io items |
| `issue` | Plain English description of the problem |

Examples of `mismatch_type` values:

- `partner_brand`
- `global_brand`
- `year`
- `partner_brand, year`
- `missing job_number`
- `missing partner_brand`

## 11. Technical requirements

| Area | Requirement |
|---|---|
| Language | Python 3.11+ (3.9 reached end of life in October 2025 and must not be used for new tooling) |
| Platform | Provisioned Frame.io V4 account. The legacy V2 API does not expose custom metadata fields and is out of the question for this tool |
| API | Frame.io V4 API (`api.frame.io/v4/...`) with read access to the relevant account, workspace, projects, files and metadata field values |
| Authentication | OAuth 2.0 via Adobe IMS using a Server-to-Server credential created in the Adobe Developer Console, for accounts administered through the Adobe Admin Console. Accounts still mid-migration may use a legacy developer token with the `x-frameio-legacy-token-auth: true` header, but treat this as temporary and plan for IMS |
| Pagination | Handle paginated V4 list responses; never assume a single page |
| Rate limits | Respect HTTP 429 responses with exponential backoff and retry |
| Input formats | CSV and XLSX |
| Output format | XLSX workbook with four named tabs |
| Libraries | `httpx` or `requests`, `pandas`, `openpyxl` |
| Config | Separate config file for credentials, account and workspace IDs, status filters, column mappings and alias rules. Credentials must never be committed to source control |
| Deduplication | Frame.io records grouped by `job_number` before comparison; version stacks counted once per Section 8.2 |
| Error handling | Clear errors for authentication failures, API failures, missing columns, empty files and invalid config |
| Logging | Console summary of total jobs checked, counts by tab, and any duplicate job numbers found in the job list |
| Performance | Complete a run in under 2 minutes for up to 5,000 items, within rate limits |

## 12. Process requirements

The script is one part of the process. The wider process is defined below.

### 12.0 Pre-build validation (build gate)

Before any build work starts, you must confirm that custom metadata field values are readable through the V4 API for this specific account. Reading custom fields via the V4 API depends on how the fields are configured, and access to project-scoped fields has known gaps. To pass this gate:

1. Create or confirm the four fields in Section 7.1 as account-level custom fields.
2. Tag a small test set of files across at least two projects.
3. Retrieve those field values through the V4 API using the production authentication method.

If step 3 fails, escalate to Frame.io support before committing to this design. Do not start the build until the gate passes.

### 12.1 Metadata entry

The team enters metadata consistently in Frame.io, especially:

- `job_number`
- `partner_brand`

Without those fields the script still runs, but its output is a backfill worklist rather than a reconciliation report.

### 12.2 Job list export

The user provides a current export from the job list each time the script runs. The export must use the expected columns and status values.

### 12.3 Review of output

After each run, the reviewer works through:

- missing jobs
- missing job list records
- mismatches in metadata
- items with incomplete tagging

The workbook acts as the exception report.

### 12.4 Follow-up actions

The likely follow-up actions are:

- add missing metadata in Frame.io
- correct incorrect metadata in Frame.io
- investigate whether missing jobs were actually delivered
- investigate whether unmatched Frame.io items were logged correctly in the job list

## 13. Assumptions

This PRD assumes that:

- the account is on Frame.io V4, or will complete migration before build
- the required custom metadata fields exist or can be created at account level
- the team will enter metadata as part of the upload or review process
- the job list contains a dependable `job_number`
- the job list can be exported in a consistent format
- the first release is a reporting and reconciliation tool, not an automated workflow engine

## 14. Success criteria

The solution is successful when the following acceptance criteria pass.

- When you run the script with valid inputs, it completes without errors and writes the workbook to the configured location.
- When you run the script twice with the same inputs, you get identical output.
- Every job list record that passes the status filter appears on exactly one tab.
- Every Frame.io item appears on exactly one tab, either grouped under its `job_number` or listed individually as missing metadata.
- When you open the workbook as a non-technical reviewer, you can act on every row without reading code or using the API.
- After the first run, the Metadata mismatches tab gives the team a complete, prioritisable backfill worklist. After backfill, subsequent runs show only genuine exceptions.
- The process removes the need to inspect assets one by one.

## 15. Risks and dependencies

### Risks

- metadata may be missing or entered inconsistently, particularly across the legacy library
- custom field access through the V4 API may not behave as expected for this account, which is why Section 12.0 is a build gate
- the V4 API is still evolving and some endpoints sit behind an experimental version header; pin behaviour where possible and avoid experimental endpoints in v1
- brand naming may vary unless alias rules are maintained
- the job list may include records that were never meant to appear in the content library
- API rate limits may slow large runs

### Dependencies

- a provisioned Frame.io V4 account with access to the relevant workspace and metadata
- valid V4 API credentials (IMS Server-to-Server, or a legacy token during migration)
- a reliable job list export
- agreement on which statuses count as in scope for reconciliation

## 16. Future enhancements

Possible future improvements include:

- scheduled runs on a Mac or internal server
- email or Teams delivery of the workbook after each run
- a metadata backfill tool that writes corrected values back to Frame.io
- a dashboard instead of an Excel workbook
- webhook-based updates using V4 events such as `metadata.value.updated`
- metadata validation rules at upload stage

## 17. Summary

The recommended first version is a reconciliation script that reads custom metadata through the Frame.io V4 API and compares it with a filtered job list. It does not change existing structures. It uses one job-level comparison model, one clean output workbook and a short list of clear exceptions for the team to work through.

The first run doubles as a metadata backfill worklist; every run after that audits the content library without filenames or manual checks.
