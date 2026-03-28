# Glossary

Definitions of terms, acronyms, and concepts used throughout the OpenJustice documentation.

## A

### Access Token
A short-lived JWT (typically 15 minutes) used to authenticate API requests. Automatically refreshed using the refresh token.

### Audit Log
An immutable record of all system actions, including who performed the action, what was done, when it occurred, and from what IP address. Critical for accountability and compliance.

### Amber Alert
A public notification system for missing or endangered children. OpenJustice includes an Amber Alert module for rapid dissemination of information.

## B

### Badge / Badge Number
A unique identifier assigned to each police officer. Format: `{StationCode}-{Sequence}` (e.g., `HQ-00001`). Used for authentication instead of usernames.

### Background Check
A verification of an individual's criminal history. OpenJustice supports both officer-initiated (detailed) and citizen-initiated (redacted) background checks.

### BullMQ
A Node.js queue system used for background jobs, scheduled tasks, and asynchronous processing. Requires Redis.

## C

### Case Number
A unique identifier for each case following the format: `{StationCode}-{Year}-{SequentialNumber}` (e.g., `HQ-2026-00001`).

### Chain of Custody
A documented trail showing the sequence of custody, control, transfer, analysis, and disposition of physical or electronic evidence.

### Country Code
An ISO 3166-1 alpha-2 or alpha-3 code identifying the deployment country (e.g., `SLE` for Sierra Leone, `GH` for Ghana).

### CORS (Cross-Origin Resource Sharing)
A security feature that controls which domains can access the API. Configured in NestJS backend.

## D

### Data Encryption
PII (Personally Identifiable Information) such as addresses, phone numbers, and emails are encrypted at rest using AES-256-GCM encryption.

### District
An administrative subdivision below region level. Used for geographical filtering of cases and stations.

### DPG (Digital Public Good)
Software, data, AI models, standards, or content that adheres to privacy and applicable laws, standards, and best practices, and does no harm. OpenJustice is designed as a pan-African DPG.

### DTO (Data Transfer Object)
A design pattern used to transfer data between layers of the application. In OpenJustice, DTOs define the shape of data for API requests and responses.

## E

### Entity
A domain object representing a core business concept (e.g., Officer, Case, Person, Evidence). Entities contain both data and business logic.

### Evidence QR Code
A unique identifier for physical evidence following the format: `EV-{StationCode}-{Year}-{Sequence}`.

## F

### Field Tools
Mobile-accessible interfaces (USSD and WhatsApp) that allow officers to query the system from feature phones without internet access.

### Framework Configuration
System-wide settings stored in the `FrameworkConfig` table, allowing runtime customization without code changes.

## G

### GeoCrime
The geospatial analytics module that enables mapping of crime incidents, heatmap generation, and hotspot identification.

### Guard (NestJS)
A class that determines whether a request should be handled by a route handler. Used for authentication and authorization checks.

## H

### HMAC (Hash-based Message Authentication Code)
A cryptographic signature used to verify webhook integrity in inter-agency communication.

### Heatmap
A data visualization technique that represents crime density using color gradients on a map.

## I

### IndexedDB
A client-side database used by the PWA for offline data storage. Stores cached entities and sync queue operations.

### Interceptor (NestJS)
A class that can transform or modify requests/responses. Used for logging, audit trails, and data transformation.

### Inter-Agency API
External API endpoints that allow other government agencies (courts, prisons, immigration) to securely access OpenJustice data.

## J

### JWT (JSON Web Token)
A compact, URL-safe token used for authentication. Contains encoded claims about the user (officer ID, role, station).

## L

### Leaflet
An open-source JavaScript library for interactive maps. Used in the GeoCrime module for crime visualization.

## M

### Malabo Convention
The African Union Convention on Cyber Security and Personal Data Protection. OpenJustice complies with its data protection standards.

### MFA (Multi-Factor Authentication)
An authentication method requiring two or more verification factors. OpenJustice supports TOTP-based MFA.

### Middleware (NestJS)
Functions executed before route handlers. Used for logging, request validation, and authentication.

## N

### National ID / NIN (National Identification Number)
A unique identifier issued by a country's national identification authority. Field name is configurable per country (e.g., NIN in Sierra Leone, Ghana Card in Ghana).

### NestJS
A progressive Node.js framework for building efficient, scalable server-side applications. OpenJustice backend is built with NestJS 11.

### Next.js
A React framework for production-grade applications. OpenJustice frontend is built with Next.js 16 using the App Router.

## O

### Offense Category
A hierarchical classification of crimes (e.g., theft → petty theft, grand theft). Configurable per country's penal code.

### Offline-First
An architectural pattern where applications are designed to work without network connectivity, syncing data when connection is restored.

### Optimistic Update
A UI pattern where the interface immediately reflects changes before the server confirms them. If the server request fails, the UI reverts.

## P

### Permission
A granular access right defined by resource, action, and scope (e.g., `cases:read:station`).

### Person
An individual involved in the criminal justice system (suspect, victim, witness, informant, or wanted person).

### PIN (Personal Identification Number)
An 8-digit numeric code used for officer authentication. Hashed using Argon2id before storage.

### Prisma
A next-generation ORM (Object-Relational Mapping) tool for Node.js and TypeScript. Used for all database operations in OpenJustice.

### PWA (Progressive Web App)
A web application that can be installed on devices and works offline. OpenJustice frontend is a PWA for field officers.

## Q

### QR Code
A two-dimensional barcode used to uniquely identify evidence items. Generated automatically for each evidence entry.

## R

### RBAC (Role-Based Access Control)
An authorization system where permissions are assigned to roles, and roles are assigned to users. OpenJustice has 6 default roles.

### Redis
An in-memory data store used for caching, session management, and BullMQ queues.

### Refresh Token
A long-lived token (typically 7 days) used to obtain new access tokens without re-authentication. Stored in HTTP-only cookies.

### Region
A large administrative subdivision of a country (e.g., Northern Region, Eastern Region). Used for geographical data organization.

### Repository
A data access layer that encapsulates database operations for a specific entity. Implements CRUD operations and queries.

## S

### Service Worker
A JavaScript file that runs in the background, enabling offline functionality, push notifications, and background sync.

### Severity
The seriousness level of a case: `minor`, `major`, or `critical`.

### shadcn/ui
A collection of re-usable components built with Radix UI and Tailwind CSS. Components are copied into the codebase, not installed as dependencies.

### Station
A police station or law enforcement facility. Each station has a unique code used in case numbering and evidence tracking.

### Station Code
A unique identifier for a police station (e.g., `HQ` for headquarters, `CS` for Central Station).

### Sync Queue
A client-side queue of operations (create, update, delete) performed while offline, waiting to be synced to the server.

## T

### TOTP (Time-Based One-Time Password)
An algorithm that generates a one-time password using the current time. Used for MFA.

### TypeScript
A typed superset of JavaScript. All OpenJustice code is written in TypeScript for type safety and better developer experience.

## U

### USSD (Unstructured Supplementary Service Data)
A protocol used by GSM cellular networks to communicate with service providers. Accessible from feature phones without internet. OpenJustice supports USSD queries.

## V

### Validation
The process of ensuring data meets specific criteria before processing. OpenJustice uses Zod for schema validation on both frontend and backend.

## W

### Wanted Person
An individual with an active arrest warrant. OpenJustice maintains a wanted persons database with public search capabilities.

### Ward
The smallest administrative subdivision in some countries. Used for fine-grained geospatial analysis.

### Webhook
An HTTP callback that delivers real-time information to other systems. Used in inter-agency integration for event notifications.

### WhatsApp Integration
A channel allowing officers to query OpenJustice via WhatsApp messages, useful for smartphones with limited data.

## Z

### Zod
A TypeScript-first schema validation library. Used throughout OpenJustice for input validation and type inference.

### Zustand
A small, fast, and scalable state management solution for React applications. Used for global state management in OpenJustice frontend.

---

## Acronyms Quick Reference

| Acronym | Full Name |
|---------|-----------|
| API | Application Programming Interface |
| CORS | Cross-Origin Resource Sharing |
| CRUD | Create, Read, Update, Delete |
| DTO | Data Transfer Object |
| DPG | Digital Public Good |
| HMAC | Hash-based Message Authentication Code |
| HSL | Hue, Saturation, Lightness |
| JWT | JSON Web Token |
| MFA | Multi-Factor Authentication |
| NIN | National Identification Number |
| ORM | Object-Relational Mapping |
| PII | Personally Identifiable Information |
| PIN | Personal Identification Number |
| PWA | Progressive Web App |
| RBAC | Role-Based Access Control |
| SHA | Secure Hash Algorithm |
| SSE | Server-Sent Events |
| TOTP | Time-Based One-Time Password |
| USSD | Unstructured Supplementary Service Data |
| WCAG | Web Content Accessibility Guidelines |

---

**Last Updated:** February 10, 2026
**See Also:** [Default Roles](default-roles.md), [Case Numbering](case-numbering.md), [FAQ](faq.md)
