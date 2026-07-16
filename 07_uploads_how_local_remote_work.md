# How Local & Remote Uploads Work

**Source:** https://next.developer.frame.io/platform/docs/guides/uploading-to-frame-io/how-local-remote-uploads-work
**Captured:** 16 July 2026

This guide details the full flow to upload files using the Frame.io V4 API, covering the raw API requests and responses for both local and remote uploads. For upload implementations with built-in chunking, retries, and progress tracking, see the Python SDK Upload Guide.

## Prerequisites

- A Frame.io V4 account administered via the [Adobe Admin Console](https://adminconsole.adobe.com/), OR an account [switched to Adobe authentication](https://help.frame.io/en/articles/11758018-connecting-to-adobe-authentication)
- Logged into the [Adobe Developer Console](https://developer.adobe.com/console) with the Frame.io API added to a new or existing project
- Generated the appropriate authentication credentials for your project
- Successfully used those credentials to generate an access token

## Choosing your upload method

Two ways to upload a file:

- **Create File (local upload)**: use when the media is locally accessible to your application, similar to dragging a file from your desktop
- **Create File (remote upload)**: use when the media is accessed over the network, such as through an integration with another service

## Remote Upload

Select the **Create File (remote upload)** endpoint. The request body requires the file name and its source URL.

**Remote upload currently has a 50 GB file size limit.** For files larger than 50 GB, use local upload instead.

### Request Example

```json
{
    "data": {
        "name": "my_file.jpg",
        "source_url": "https://upload.wikimedia.org/wikipedia/commons/e/e1/White_Pixel_1x1.jpg"
    }
}
```

### Response Example

```json
{
    "data": {
        "id": "93e4079d-0a8a-4bf3-96cd-e6a03c465e5e",
        "name": "my_file.jpg",
        "status": "created",
        "type": "file",
        "file_size": 518,
        "updated_at": "2025-06-26T20:14:33.796116Z",
        "media_type": "image/jpeg",
        "parent_id": "2e426fe0-f965-4594-8b2b-b4dff1dc00ec",
        "project_id": "7e46e495-4444-4555-8649-bee4d391a997",
        "created_at": "2025-06-26T20:14:33.159489Z",
        "view_url": "https://next.frame.io/project/7e46e495-4444-4555-8649-bee4d391a997/view/93e4079d-0a8a-4bf3-96cd-e6a03c465e5e"
    },
    "links": {
        "status": "/v4/accounts/6f70f1bd-7e89-4a7e-b4d3-7e576585a181/files/93e4079d-0a8a-4bf3-96cd-e6a03c465e5e/status"
    }
}
```

## Local Upload

Select the **Create File (local upload)** endpoint. The request body requires the file name and its file size in bytes.

### Request Example

```json
{
    "data": {
        "name": "my_file.jpg",
        "file_size": 50645990
    }
}
```

### Response Example

If successful, a placeholder file resource is created without any content. Depending on file size, the response includes one or more `upload_urls`:

```json
{
    "data": {
        "id": "fa18ba7b-b3ee-4dd6-9b31-bd07e554241d",
        "name": "my_file.jpg",
        "status": "created",
        "type": "file",
        "file_size": 50645990,
        "updated_at": "2025-06-26T20:08:06.823170Z",
        "media_type": "image/jpeg",
        "parent_id": "2e426fe0-f965-4594-8b2b-b4dff1dc00ec",
        "project_id": "7e46e495-4444-4555-8649-bee4d391a997",
        "created_at": "2025-06-26T20:08:06.751313Z",
        "upload_urls": [
            { "size": 16881997, "url": "https://frameio-uploads-development.s3-accelerate.amazonaws.com/parts/.../part_1?..." },
            { "size": 16881997, "url": "https://frameio-uploads-development.s3-accelerate.amazonaws.com/parts/.../part_2?..." },
            { "size": 16881996, "url": "https://frameio-uploads-development.s3-accelerate.amazonaws.com/parts/.../part_3?..." }
        ],
        "view_url": "https://next.frame.io/project/7e46e495-4444-4555-8649-bee4d391a997/view/fa18ba7b-b3ee-4dd6-9b31-bd07e554241d"
    }
}
```

**Important upload requirements** for the subsequent upload request(s):

- The HTTP request method must be `PUT`
- The `x-amz-acl` header must be included and set to `private`
- The `Content-Type` header must match the `media_type` specified in the original Create File (local upload) request — true even when uploading the file as separate parts

## Multi-part Upload

When a file results in more than one upload URL, split the source file into chunks and issue a PUT request for each. The Python SDK's `FrameioUploader` handles chunking, parallel uploads, retries, and progress tracking out of the box. For manual implementation:

### Python Implementation Example

```python
import requests
import math
import mimetypes
from tqdm import tqdm  # For progress bar

def upload_file_in_chunks(file_path: str, upload_urls: list[str], content_type: str | None = None, chunk_size: int | None = None) -> bool:
    """
    Upload a file in chunks using presigned URLs.
    """
    try:
        # Auto-detect content type based on file extension
        if content_type is None:
            detected_content_type, _ = mimetypes.guess_type(file_path)
            content_type = detected_content_type  # Default fallback

        print(f"Detected content type: {content_type}")

        # Get file size
        with open(file_path, 'rb') as f:
            f.seek(0, 2)  # Seek to end of file
            file_size = f.tell()

        # Calculate chunk size if not provided
        if chunk_size is None:
            chunk_size = math.ceil(file_size / len(upload_urls))

        print(f"File size: {file_size} bytes")
        print(f"Chunk size: {chunk_size} bytes")
        print(f"Number of chunks: {len(upload_urls)}")

        # Upload each chunk
        with open(file_path, 'rb') as f:
            with tqdm(total=len(upload_urls), desc="Uploading chunks") as pbar:
                for i, url in enumerate(upload_urls):
                    start_byte = i * chunk_size
                    end_byte = min(start_byte + chunk_size, file_size)

                    # Read chunk from file
                    f.seek(start_byte)
                    chunk = f.read(end_byte - start_byte)

                    print(f"Uploading chunk {i+1}: {len(chunk)} bytes")

                    # Upload chunk with minimal headers matching the signature
                    response = requests.put(
                        url,
                        data=chunk,
                        headers={
                            'content-type': content_type,
                            'x-amz-acl': 'private'
                        }
                    )

                    if response.status_code != 200:
                        print(f"Failed to upload chunk {i+1}. Status code: {response.status_code}")
                        print(f"Response text: {response.text}")
                        print(f"Response headers: {dict(response.headers)}")
                        return False
                    else:
                        print(f"Chunk {i+1} uploaded successfully!")

                    pbar.update(1)

        return True

    except Exception as e:
        print(f"Error during upload: {str(e)}")
        return False
```

## Upload Flow Summary

1. Decide between remote upload (file accessible via URL) or local upload (file on your system)
2. Make the initial request to create the file resource with required metadata
3. For local uploads, process the returned `upload_urls` (single or multiple parts)
4. Use PUT requests with proper headers to upload file content to the provided URLs
5. Check the file status to confirm successful upload and processing

**Next steps:** once uploaded, use the returned file ID to add comments, create shares, or perform other operations using the Frame.io V4 API.
