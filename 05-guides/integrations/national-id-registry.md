# National ID registry

Guide for integrating OpenJustice with national ID registry systems.

## Overview

This guide covers integration with external national ID registry systems.

## Integration Methods

**Via Inter-Agency API:**
- API key authentication
- Webhook notifications
- Data exchange protocols

## Configuration

See [Interagency Integration API Reference](../../04-api-reference/interagency.md) for complete documentation.

## Security

All integrations use:
- SHA-256 hashed API keys
- HMAC-SHA256 webhook signatures
- IP whitelisting
- Rate limiting
- Audit logging

## Next Steps

- Review [Interagency API Documentation](../../04-api-reference/interagency.md)
- Configure agency credentials
- Test integration endpoints
