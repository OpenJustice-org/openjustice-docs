# S3 storage setup

Guide for configuring S3-compatible storage (MinIO or AWS S3) for evidence files.

## Overview

OpenJustice stores evidence files (photos, documents, videos) in S3-compatible object storage.

**Options:**
- MinIO (self-hosted, open source)
- AWS S3 (cloud, managed)
- DigitalOcean Spaces
- Google Cloud Storage (S3-compatible mode)

## Option 1: MinIO (Self-Hosted)

### Installation

```bash
# Download MinIO
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
sudo mv minio /usr/local/bin/

# Create data directory
sudo mkdir -p /data/minio
sudo chown minio:minio /data/minio

# Start MinIO
minio server /data/minio --console-address ":9001"
```

### Create Bucket

```bash
# Install MinIO client
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/

# Configure
mc alias set local http://localhost:9000 minioadmin minioadmin

# Create bucket
mc mb local/openjustice-evidence

# Set private access
mc anonymous set none local/openjustice-evidence
```

### OpenJustice Configuration

```bash
# .env
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=your_secure_password
S3_BUCKET=openjustice-evidence
S3_REGION=us-east-1
```

## Option 2: AWS S3

### Create S3 Bucket

```bash
# Create bucket
aws s3 mb s3://openjustice-evidence-yourorg --region us-east-1

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket openjustice-evidence-yourorg \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'

# Block public access
aws s3api put-public-access-block \
  --bucket openjustice-evidence-yourorg \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

### Create IAM User

```bash
# Create user
aws iam create-user --user-name openjustice-s3-user

# Attach policy
aws iam put-user-policy --user-name openjustice-s3-user \
  --policy-name openjustice-s3-access \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": [
        "arn:aws:s3:::openjustice-evidence-yourorg",
        "arn:aws:s3:::openjustice-evidence-yourorg/*"
      ]
    }]
  }'

# Create access key
aws iam create-access-key --user-name openjustice-s3-user
```

### OpenJustice Configuration

```bash
# .env
S3_ENDPOINT=https://s3.amazonaws.com
S3_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
S3_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
S3_BUCKET=openjustice-evidence-yourorg
S3_REGION=us-east-1
```

## Testing

```bash
# Test file upload via API
curl -X POST https://api.openjustice.yourpolice.gov/api/v1/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@test-image.jpg" \
  -F "type=evidence"
```

## Best Practices

1. **Enable encryption** — AES-256 encryption at rest
2. **Backup bucket** — Replicate to different region/provider
3. **Lifecycle policies** — Archive old evidence to Glacier
4. **Monitor costs** — Track storage usage
5. **Access control** — Use IAM policies, never public buckets

## Next Steps

- [National ID Registry](national-id-registry.md) — ID verification integration
- [Custom Webhooks](custom-webhooks.md) — External system integration
