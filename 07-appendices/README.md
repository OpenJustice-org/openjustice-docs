# Appendices

This section contains reference materials, technical specifications, and frequently asked questions for OpenJustice.

## Contents

### Reference Documentation

1. **[Glossary](glossary.md)** - Terms and definitions used throughout OpenJustice
2. **[Database Schema Reference](database-schema-reference.md)** - Complete Prisma schema with field descriptions
3. **[Environment Variables](environment-variables.md)** - Complete .env reference for server and client
4. **[Default Roles](default-roles.md)** - Built-in roles with permission matrices

### System Specifications

5. **[Offense Codes](offense-codes.md)** - Sierra Leone offense categories (expandable to other countries)
6. **[Case Numbering](case-numbering.md)** - Case number format specification and examples
7. **[Chain of Custody](chain-of-custody.md)** - Evidence chain of custody JSON format and legal requirements

### Support Resources

8. **[FAQ](faq.md)** - Frequently asked questions with answers
9. **[Changelog](changelog.md)** - Version history and release notes

## How to Use This Section

### For Developers

The appendices provide technical specifications needed for:

- **Database design** - Complete schema with relationships
- **Configuration** - Environment variables for all features
- **Validation** - Data formats and business rules
- **Integration** - External system interfaces

### For Administrators

Reference materials for:

- **User management** - Role permissions and access control
- **System configuration** - Country-specific customization
- **Case management** - Numbering schemes and workflows
- **Evidence handling** - Chain of custody procedures

### For End Users

Helpful resources for:

- **Terminology** - Understanding OpenJustice concepts
- **Troubleshooting** - Common issues and solutions
- **Updates** - What's new in each version

## Quick Reference

### Common Terms

| Term | Definition | Learn More |
|------|------------|------------|
| **Badge** | Unique officer identifier | [Glossary](glossary.md#badge) |
| **NIN** | National Identification Number | [Glossary](glossary.md#nin) |
| **RBAC** | Role-Based Access Control | [Default Roles](default-roles.md) |
| **PWA** | Progressive Web App | [Glossary](glossary.md#pwa) |
| **JWT** | JSON Web Token | [Glossary](glossary.md#jwt) |

### Key Specifications

| Specification | Details | Reference |
|---------------|---------|-----------|
| **Case Number Format** | `{StationCode}-{Year}-{Sequence}` | [Case Numbering](case-numbering.md) |
| **QR Code Format** | `EV-{StationCode}-{Year}-{Sequence}` | [Chain of Custody](chain-of-custody.md) |
| **Max File Size** | 50 MB | [Environment Variables](environment-variables.md) |
| **JWT Expiry** | 15 minutes (access), 7 days (refresh) | [Environment Variables](environment-variables.md) |

### Default Configuration

| Setting | Default Value | Customizable |
|---------|---------------|--------------|
| **Country Code** | SLE (Sierra Leone) | Yes |
| **National ID Label** | NIN | Yes |
| **Date Format** | dd/MM/yyyy | Yes |
| **Time Format** | 24-hour | Yes |
| **PIN Expiry** | 90 days | Yes |

## Related Documentation

### Backend

- **[Architecture Overview](../03-architecture/README.md)** - System architecture
- **[API Reference](../04-api-reference/README.md)** - Complete API documentation
- **[Guides](../05-guides/README.md)** - Implementation guides

### Frontend

- **[Frontend Overview](../06-frontend/README.md)** - Client architecture
- **[UI Components](../06-frontend/ui-components.md)** - Component library
- **[Forms & Validation](../06-frontend/forms-validation.md)** - Form patterns

## Contributing to Appendices

Help improve this reference documentation:

1. **Report errors** - Submit issues for incorrect information
2. **Suggest additions** - Request new reference materials
3. **Submit clarifications** - Improve explanations

See [Contributing Guide](../05-guides/development/contributing.md) for details.

## Document Conventions

### Code Examples

```typescript
// Code examples use TypeScript
interface Example {
  property: string;
}
```

```bash
# Shell commands use bash
npm install package-name
```

### Placeholders

Values you need to replace:

- `<your-value>` - Required placeholder
- `[optional-value]` - Optional placeholder
- `{variable}` - Dynamic value (e.g., `{stationCode}`)

### Admonitions

**Note:** Additional information
**Important:** Critical information
**Warning:** Potential issues
**Tip:** Helpful suggestions

## Version Information

- **OpenJustice Version:** 1.0.0
- **Documentation Last Updated:** February 10, 2026
- **NestJS Version:** 11.x
- **Next.js Version:** 16.x

---

**Need help?** Check the [FAQ](faq.md) or [Troubleshooting Guide](../05-guides/troubleshooting/README.md).
