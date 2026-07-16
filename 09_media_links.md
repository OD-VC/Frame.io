# Media Links

**Source:** https://next.developer.frame.io/platform/docs/guides/media-links
**Captured:** 16 July 2026

Frame.io stores and processes files uploaded to your projects — images, videos, PDFs, and more. When you retrieve a file via the API, the base response includes core metadata like the file name, status, and a `view_url` for opening it in the Frame.io app. To access the actual file content — the original, a preview, or different quality renditions — you use **includes**.

This guide covers the media link includes available on the **List Files** and **Get File** endpoints.

## What are includes?

Includes are optional fields you can request alongside a file response. By default the API returns only core file metadata — name, status, type, timestamps, and `view_url`. Includes let you opt in to additional data, keeping responses lean.

### How to add includes

Pass a comma-separated list of include names as the `include` query parameter on any **Get File** or **List Files** request:

```bash
# Single include
GET /v4/accounts/{account_id}/files/{file_id}?include=media_links.thumbnail

# Multiple includes
GET /v4/accounts/{account_id}/files/{file_id}?include=media_links.thumbnail,media_links.original

# Includes on List Files
GET /v4/accounts/{account_id}/folders/{folder_id}/files?include=media_links.thumbnail
```

Includes work the same way on single-file and list endpoints. On List Files they resolve for every file in the response. Includes that aren't requested are omitted from the response entirely.

### SDK examples

```python
import frameio

client = frameio.Frameio(auth="<YOUR_TOKEN>")

file = client.files.get(
    file_id="93e4079d-0a8a-4bf3-96cd-e6a03c465e5e",
    include=["media_links.thumbnail", "media_links.original"]
)

print(file.media_links.thumbnail.url)
```

```typescript
import Frameio from "frameio";

const client = new Frameio({ auth: "<YOUR_TOKEN>" });

const file = await client.files.get("93e4079d-0a8a-4bf3-96cd-e6a03c465e5e", {
  include: ["media_links.thumbnail", "media_links.original"],
});

console.log(file.media_links?.thumbnail?.url);
```

## Media link includes overview

- `media_links.original` — the original uploaded file, exactly as uploaded
- `media_links.thumbnail` — a PNG preview image for display purposes
- `media_links.high_quality` — the best available processed rendition
- `media_links.efficient` — the smallest available rendition for low-bandwidth use cases
- `media_links.video_h264_180` — a low-resolution 180p H264 video transcode for streaming and playback
- `media_links.scrub_sheet` — a WebP sprite sheet of video frame thumbnails for building scrubbing UI

## media_links.original

Signed URLs pointing to the **original file exactly as it was uploaded** — no processing, no conversion.

| Field | Type | Description |
|---|---|---|
| `download_url` | string \| null | Signed URL that forces a file download (`Content-Disposition: attachment`) |
| `inline_url` | string \| null | Signed URL that opens the file directly in the browser (`Content-Disposition: inline; filename=<name>`) |

Use when you need the source file — e.g. downloading the original MOV, MP4, MXF, AVI, PSD, PNG, or TIFF, or passing original bytes to another system.

**These URLs are temporary signed S3 URLs — they expire. Do not cache or store them; request a fresh URL each time.**

## media_links.thumbnail

A **PNG preview image** of the asset, capped at 540px tall. This is a processed rendition — not the original file — and watermarks may be applied depending on account settings.

| Field | Type | Description |
|---|---|---|
| `download_url` | string \| null | Signed URL that forces a download of the PNG thumbnail |
| `url` | string \| null | Signed URL that serves the PNG thumbnail inline (no `Content-Disposition` header) |

Use for displaying visual previews — grid views, galleries, file pickers. Loads faster than the original and is always web-safe PNG.

## media_links.high_quality

A download URL for the **best available processed rendition**. Frame.io processes uploads through a resolution ladder maxing out at 2160p. The API returns the highest rendition available **at the time of the request** — if only 540p has finished processing, you get 540p until higher renditions are ready.

| Field | Type | Description |
|---|---|---|
| `download_url` | string \| null | Signed URL for the highest quality rendition available at request time |

Use when you want the best quality without the original. For the highest possible quality, check the file `status` field and request this include once the file is `ready`.

## media_links.efficient

A download URL for the **smallest available processed rendition** — the opposite of `high_quality`.

| Field | Type | Description |
|---|---|---|
| `download_url` | string \| null | Signed URL for the smallest/most efficient rendition |

Use when bandwidth or file size matters more than quality.

## media_links.video_h264_180

Streaming and download URLs for a **low-resolution 180p H264 video transcode**.

This is a **legacy include** — it will be `null` if a 180p transcode was not generated. For most use cases prefer `media_links.efficient`. There is **no audio** in the video_h264_180 file; it is intended for very efficient previews.

| Field | Type | Description |
|---|---|---|
| `download_url` | string \| null | Signed URL to download the 180p H264 video |
| `url` | string \| null | Signed URL for streaming the 180p H264 video |

## media_links.scrub_sheet

A **WebP sprite sheet** — a single image containing a grid of video frame thumbnails sampled evenly across the video duration, for building video scrubbing UI.

Generated for **video assets only**; returns `null` URLs for images, PDFs, and other non-video files.

| Field | Type | Description |
|---|---|---|
| `download_url` | string \| null | Signed URL to download the WebP sprite sheet |
| `url` | string \| null | Signed URL to load the WebP sprite sheet inline |
| `metadata` | object \| null | Tile layout information for extracting individual frames (**experimental API only**) |

`metadata` fields: `tile_x` (columns), `tile_y` (rows), `thumb_width`, `thumb_height`, `padding` (px gap), `frames` (total frames sampled).

### Extracting a frame from the sprite sheet

```javascript
function getFrameOffset(frameIndex, metadata) {
  const { tile_x, thumb_width, thumb_height, padding } = metadata;

  const col = frameIndex % tile_x;
  const row = Math.floor(frameIndex / tile_x);

  return {
    x: col * (thumb_width + padding),
    y: row * (thumb_height + padding),
    width: thumb_width,
    height: thumb_height,
  };
}

function applyFrameToElement(el, frameIndex, scrubSheet) {
  const { x, y, width, height } = getFrameOffset(frameIndex, scrubSheet.metadata);

  el.style.backgroundImage = `url(${scrubSheet.url})`;
  el.style.backgroundPosition = `-${x}px -${y}px`;
  el.style.width = `${width}px`;
  el.style.height = `${height}px`;
}

function positionToFrameIndex(currentSeconds, durationSeconds, metadata) {
  const progress = currentSeconds / durationSeconds;
  return Math.min(
    Math.floor(progress * metadata.frames),
    metadata.frames - 1
  );
}
```

The `metadata` field is only available on the experimental API version. On the stable v4 API, `scrub_sheet` returns `download_url` and `url` only.

## Combining multiple includes

```bash
GET /v4/accounts/{account_id}/files/{file_id}?include=media_links.thumbnail,media_links.original
```

## Choosing the right include

| Goal | Include to use |
|---|---|
| Show a preview image in your UI | `media_links.thumbnail` |
| Let a user download the original file | `media_links.original` |
| Open the original file directly in the browser | `media_links.original` → `inline_url` |
| Get the best quality rendition for export | `media_links.high_quality` |
| Get a small rendition for low-bandwidth use | `media_links.efficient` |
| Stream or download a low-res video (legacy) | `media_links.video_h264_180` |
| Build a video scrubbing UI with frame previews | `media_links.scrub_sheet` |
| Navigate a user to the file in Frame.io | Use `view_url` from the base file response |

`view_url` — available on every file response without an include — is a **permanent deep-link into the Frame.io web app**. It is not a media URL; it opens the Frame.io UI and has no expiry. Use it to direct a user to review or comment on an asset directly in Frame.io.

## Include availability

Media link includes are only populated once Frame.io has finished processing the uploaded file. If you request an include immediately after upload, the URLs may be `null` while transcoding is in progress. Check the `status` field — includes will be available once status is `ready`.

---

**Note for the reconciliation tool:** `view_url` is the useful field here — a permanent, no-expiry deep link that can go straight into the workbook's paths columns so reviewers can click through to any item. The signed media URLs expire and should not be written to the report.
