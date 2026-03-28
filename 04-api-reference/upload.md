# Upload API

S3 file upload/download with presigned URLs.

## Base Path

```
/api/v1/upload
```

## Upload Flow

1. Request presigned upload URL
2. Upload file directly to S3 using presigned URL
3. Store file metadata (URL, hash) in evidence record

## Endpoints

### POST /upload/presigned

Generate presigned URL for file upload.

**Permissions:** `evidence:create:station`

**Request:**

```json
{
  "key": "evidence/2025/02/evidence-abc123.jpg",
  "contentType": "image/jpeg"
}
```

**Success Response:**

```json
{
  "success": true,
  "data": {
    "uploadUrl": "https://s3.../presigned-url",
    "key": "evidence/2025/02/evidence-abc123.jpg",
    "expiresIn": 300
  }
}
```

**Upload to S3:**

```bash
curl -X PUT "https://s3.../presigned-url" \
  -H "Content-Type: image/jpeg" \
  --data-binary @photo.jpg
```

---

### POST /upload/presigned-download

Generate presigned URL for file download.

**Permissions:** `evidence:read:station`

**Request:**

```json
{
  "key": "evidence/2025/02/evidence-abc123.jpg"
}
```

**Success Response:**

```json
{
  "success": true,
  "data": {
    "downloadUrl": "https://s3.../presigned-url",
    "expiresIn": 300
  }
}
```

---

### DELETE /upload/:key

Delete file from S3.

**Permissions:** `evidence:delete:station`

**URL:** `/upload/evidence/2025/02/evidence-abc123.jpg`

**Notes:**

- URL-encode the key path
- Cannot delete files referenced by sealed evidence
