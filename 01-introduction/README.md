# Introduction

Welcome to OpenJustice — a criminal record management system for law enforcement agencies across Africa.

## What you'll learn

This section covers:

- **What is OpenJustice?** — Overview of the system, its purpose, and capabilities
- **Pan-African Digital Public Good** — How OpenJustice works as a reusable platform for multiple countries
- **Use cases** — Scenarios where law enforcement agencies use OpenJustice
- **Features** — System capabilities
- **Deployment countries** — Target countries and adaptability considerations

## Who this documentation is for

This documentation is written for:

1. **Government Decision Makers** — Understanding if OpenJustice meets your country's needs
2. **Law Enforcement Leadership** — Evaluating operational capabilities
3. **System Administrators** — Deploying and configuring the system
4. **Developers** — Contributing to the codebase or integrating with OpenJustice
5. **IT Support Staff** — Troubleshooting and maintaining deployments

## Quick navigation

**New to OpenJustice?** Start with [What is OpenJustice?](what-is-openjustice.md) to understand the system at a high level.

**Evaluating for Your Country?** Read [Pan-African Digital Public Good](pan-african-dpg.md) and [Deployment Countries](deployment-countries.md).

**Ready to Deploy?** Jump to [Getting Started](../02-getting-started/README.md) for installation guides.

**Looking for Specific Features?** Check out [Features](features.md) for a complete capabilities list.

## Why OpenJustice?

Law enforcement agencies across Africa face shared problems:

- **Manual Record Keeping** — Paper-based systems prone to loss and inefficiency
- **Fragmented Data** — Information silos between stations and agencies
- **Limited Technology Access** — Low-connectivity areas require offline-capable systems
- **Resource Constraints** — Need cost-effective, open-source solutions
- **Cross-Border Crime** — Lack of inter-agency data sharing

OpenJustice addresses these with:

✅ **Digital Record Management** — Centralized, searchable database
✅ **Offline-First Design** — Works without internet, syncs when available
✅ **Multi-Channel Access** — Web app, USSD (feature phones), WhatsApp (smartphones)
✅ **Open Source** — No licensing fees, community-driven development
✅ **Inter-Agency Integration** — APIs and webhooks for courts, prisons, immigration
✅ **Pan-African Adaptability** — Configurable for any country's legal framework

## OpenJustice at a glance

| Aspect | Details |
|--------|---------|
| **License** | MIT (Open Source) |
| **Backend** | NestJS 11 (TypeScript) |
| **Frontend** | Next.js 16 (React 19) |
| **Database** | PostgreSQL 15+ with Prisma ORM |
| **Deployment** | Docker, Ubuntu Server, or cloud platforms |
| **Target Pilot** | Sierra Leone Police Force |
| **Multi-Country Ready** | Yes — configuration-based customization |
| **Offline Support** | Yes — PWA with service worker and IndexedDB |
| **Mobile Access** | Yes — Responsive web app, USSD, WhatsApp |
| **Inter-Agency APIs** | Yes — REST API with webhook support |
| **Security** | PIN-based auth, MFA, encrypted PII, audit logs |

## Next steps

Continue reading:

1. [What is OpenJustice?](what-is-openjustice.md) — Detailed system overview
2. [Pan-African Digital Public Good](pan-african-dpg.md) — Reusability and adaptability
3. [Use Cases](use-cases.md) — Real-world scenarios
4. [Features](features.md) — Complete capabilities list
5. [Deployment Countries](deployment-countries.md) — Target markets and customization

Or jump directly to:
- [Getting Started](../02-getting-started/README.md) — Install and run OpenJustice
- [Architecture](../03-architecture/README.md) — Technical deep dive
- [API Reference](../04-api-reference/README.md) — API documentation

---

**Questions?** Check the [FAQ](../07-appendices/faq.md) or join the community discussions.
