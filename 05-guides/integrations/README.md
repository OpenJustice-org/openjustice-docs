# Integration guides

Guides for integrating OpenJustice with external systems and services.

## Overview

OpenJustice supports integration with:
- S3-compatible storage (MinIO, AWS S3)
- National ID registries
- Court systems
- Prison systems
- Immigration systems
- Custom webhooks

## Available Guides

### Storage Integration
- **[S3 Storage](s3-storage.md)** — MinIO/AWS S3 setup for evidence files

### System Integrations
- **[National ID Registry](national-id-registry.md)** — National ID verification API integration
- **[Court System](court-system.md)** — Court case management integration
- **[Prison System](prison-system.md)** — Inmate management integration
- **[Immigration System](immigration-system.md)** — Visa/immigration verification

### Custom Integrations
- **[Custom Webhooks](custom-webhooks.md)** — Creating custom webhook integrations

## Integration Architecture

```
OpenJustice
      ↓
  Inter-Agency API (Authenticated)
      ↓
  ┌────────────────┬──────────────┬─────────────┐
  │                │              │             │
Court System   Prison System  Immigration  National ID
                                             Registry
```

## Security

All integrations use:
- **API Key authentication** (SHA-256 hashed)
- **HMAC-SHA256 webhook signing**
- **IP whitelisting**
- **Rate limiting**
- **Audit logging**

## Next Steps

Start with:
1. **[S3 Storage](s3-storage.md)** — Required for evidence files
2. **[National ID Registry](national-id-registry.md)** — Optional ID verification
3. **[Custom Webhooks](custom-webhooks.md)** — For other integrations
