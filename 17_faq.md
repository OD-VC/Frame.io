# FAQ

**Source:** https://next.developer.frame.io/platform/docs/resources/faq
**Captured:** 16 July 2026

> Note: the source page renders questions as collapsible headings that don't survive markdown export, so some answers below appear without their question text. Answers are grouped under their original section headings.

The Frame.io API allows developers to integrate Frame.io's surface for creatives and their teams to manage their work.

## General Questions

- The Frame V4 API reference pages are [here](https://developer.adobe.com/frameio/api/current/).
- For assistance, contact the Frame.io support team via chat on the [Support Site](https://help.frame.io/en/). Enterprise customers may be directed to their Customer Success Manager.
- V4 represents an expansion from primarily serving post-production video professionals to a discipline-agnostic platform for creatives and creative managers. Frame.io acts as a central canvas for multi-disciplinary teams.
- Centralise, organise, and build end-to-end creative workflows at scale leveraging Metadata, Custom Fields, and Collections.
- Frame.io helps creative teams reduce revision cycles with advanced review, commenting, and annotation capabilities across a broad set of media types.
- Customise and share creative work from one central place.
- View and manage all users, workspaces, and projects in one place; take bulk actions and export information.
- A REST API documented via the OpenAPI 3.0 specification can connect Frame.io to existing systems for custom workflows.

## Compatibility Questions

- **Is the new API backward compatible? No.** The Frame.io product released at Adobe MAX operates in fundamentally different ways and emphasises different workflows than the legacy version. The new API is not backward compatible.
- The V4 API is being designed to support an additional level of versioning via a custom HTTP header, allowing clients to opt into experimental endpoints, avoid breaking changes, and get backward-compatibility guarantees within the `/v4` namespace.
- **All automations using legacy developer tokens will no longer work for V4 accounts. There is no way to migrate them to V4.**

## Availability Questions

- The V4 API is currently available for new Enterprise customers and select customers and partners via testing accounts.
- **Collections:** no Collections endpoints are publicly available yet, but Collections management is under development.

## Media & Files

URLs returned in `media_links` includes (such as `download_url`, `inline_url`, and `url`) are **temporary signed URLs** — they expire and cannot be reused indefinitely.

| URL type | Expiry |
|---|---|
| Download and inline URLs (`original`, `high_quality`, `efficient`, `video_h264_180`) | Up to 24 hours |
| Thumbnail and preview URLs (`thumbnail`) | Up to 24 hours |

In practice, expiry is aligned to UTC noon or midnight, so the actual time remaining when you receive a URL may be anywhere between a few minutes and 24 hours depending on when the request is made.

**Do not store or cache these URLs.** Always request a fresh set of `media_links` each time you need to serve or access a file. Attempting to use an expired URL results in a `403` error from the CDN.

## Integration Questions

- The existing **Zapier integration does not work with V4 yet** but is in development.
- (Second integration, likely Make/other): no, not yet, but in development.
