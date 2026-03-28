# Default Roles

OpenJustice includes 6 pre-configured roles with hierarchical permissions based on the Role-Based Access Control (RBAC) system.

## Role Hierarchy

```
Level 1: SuperAdmin (Highest privileges)
Level 2: Admin
Level 3: StationCommander
Level 4: Officer
Level 5: EvidenceClerk
Level 6: Viewer (Read-only)
```

**Principle:** Lower level numbers have higher privileges.

---

## Role Details

### 1. SuperAdmin (Level 1)

**Description:** System administrators with full access to all features and data across all stations nationwide.

**Typical Users:**
- National IT administrators
- System operators
- DPG platform maintainers

**Permissions:**

| Resource | Actions | Scope |
|----------|---------|-------|
| Cases | create, read, update, delete, export | national |
| Persons | create, read, update, delete, export | national |
| Evidence | create, read, update, delete, export | national |
| Officers | create, read, update, delete, export | national |
| Stations | create, read, update, delete | national |
| Roles | create, read, update, delete | national |
| Alerts | create, read, update, delete, publish | national |
| Background Checks | read, export | national |
| Reports | create, read, export | national |
| Audit Logs | read, export | national |
| Framework Config | create, read, update, delete | national |

**Special Abilities:**
- Manage officers across all stations
- Create and modify roles
- Access system configuration
- View all audit logs
- Export data nationwide
- Manage inter-agency integrations

---

### 2. Admin (Level 2)

**Description:** Regional or headquarters administrators with broad access to manage operations within their region.

**Typical Users:**
- Regional commanders
- HQ administrators
- Senior officers

**Permissions:**

| Resource | Actions | Scope |
|----------|---------|-------|
| Cases | create, read, update, delete, export | region |
| Persons | create, read, update, delete, export | region |
| Evidence | create, read, update, delete | region |
| Officers | create, read, update | region |
| Stations | read, update | region |
| Alerts | create, read, update, delete, publish | region |
| Background Checks | read, export | region |
| Reports | create, read, export | region |
| Audit Logs | read | region |

**Restrictions:**
- Cannot create or delete roles
- Cannot access system configuration
- Limited to regional scope

---

### 3. StationCommander (Level 3)

**Description:** Station-level managers responsible for their station's operations and officers.

**Typical Users:**
- Station commanders
- OC (Officer in Charge)
- Station managers

**Permissions:**

| Resource | Actions | Scope |
|----------|---------|-------|
| Cases | create, read, update, delete, export | station |
| Persons | create, read, update, delete | station |
| Evidence | create, read, update | station |
| Officers | create, read, update | station |
| Stations | read | station |
| Alerts | create, read, update, publish | station |
| Background Checks | read | station |
| Reports | create, read, export | station |
| Audit Logs | read | station |

**Special Abilities:**
- Manage officers within their station
- Approve evidence submissions
- Publish station-level alerts
- Generate station reports

**Restrictions:**
- Cannot delete evidence
- Cannot access other stations' data
- Cannot manage roles

---

### 4. Officer (Level 4)

**Description:** Front-line officers conducting investigations and creating cases.

**Typical Users:**
- Police officers
- Detectives
- Investigators

**Permissions:**

| Resource | Actions | Scope |
|----------|---------|-------|
| Cases | create, read, update | own + station |
| Persons | create, read, update | station |
| Evidence | create, read | station |
| Officers | read | station |
| Stations | read | station |
| Alerts | read | station |
| Background Checks | create, read | station |
| Reports | read | station |
| Vehicles | create, read, update | station |

**Special Abilities:**
- Create and manage own cases
- View station cases
- Register persons
- Collect evidence
- Request background checks
- Use USSD/WhatsApp field tools

**Restrictions:**
- Cannot delete cases or evidence
- Cannot manage officers
- Cannot export data
- Cannot publish alerts

---

### 5. EvidenceClerk (Level 5)

**Description:** Specialists responsible for evidence management and chain of custody.

**Typical Users:**
- Evidence room clerks
- Forensic officers
- Property room managers

**Permissions:**

| Resource | Actions | Scope |
|----------|---------|-------|
| Cases | read | station |
| Persons | read | station |
| Evidence | create, read, update, export | station |
| Officers | read | station |
| Stations | read | station |
| Background Checks | read | station |

**Special Abilities:**
- Full evidence management
- Update chain of custody
- Seal evidence
- Generate evidence reports
- Export evidence data

**Restrictions:**
- Cannot create or modify cases
- Cannot register persons
- Cannot create alerts
- Cannot manage officers

---

### 6. Viewer (Level 6)

**Description:** Read-only access for auditors, analysts, or external reviewers.

**Typical Users:**
- Auditors
- Data analysts
- Court liaisons
- External reviewers

**Permissions:**

| Resource | Actions | Scope |
|----------|---------|-------|
| Cases | read | station |
| Persons | read | station |
| Evidence | read | station |
| Officers | read | station |
| Stations | read | station |
| Alerts | read | station |
| Background Checks | read | station |
| Reports | read | station |

**Restrictions:**
- No create, update, or delete permissions
- No data export
- No field tool access
- Read-only access to assigned station

---

## Permission Scopes

### Own
Access only to resources created by the officer.

**Example:** Officer can only update cases they created.

### Station
Access to all resources within the officer's assigned station.

**Example:** Officer can view all cases at their station.

### Region
Access to all resources within the officer's region.

**Example:** Admin can manage all cases in the Northern Region.

### National
Access to all resources across all stations nationwide.

**Example:** SuperAdmin can access all cases in the country.

---

## Permission Format

Permissions follow the structure:

```
{resource}:{action}:{scope}
```

**Examples:**
- `cases:read:station` - Read cases at own station
- `cases:create:own` - Create cases (own scope)
- `persons:delete:national` - Delete persons nationwide
- `officers:update:region` - Update officers in region

---

## Permission Matrix

Complete permission matrix for all roles:

| Resource | SuperAdmin | Admin | StationCommander | Officer | EvidenceClerk | Viewer |
|----------|------------|-------|------------------|---------|---------------|--------|
| **Cases** |
| Create | ✅ National | ✅ Region | ✅ Station | ✅ Own | ❌ | ❌ |
| Read | ✅ National | ✅ Region | ✅ Station | ✅ Station | ✅ Station | ✅ Station |
| Update | ✅ National | ✅ Region | ✅ Station | ✅ Own | ❌ | ❌ |
| Delete | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| Export | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| **Persons** |
| Create | ✅ National | ✅ Region | ✅ Station | ✅ Station | ❌ | ❌ |
| Read | ✅ National | ✅ Region | ✅ Station | ✅ Station | ✅ Station | ✅ Station |
| Update | ✅ National | ✅ Region | ✅ Station | ✅ Station | ❌ | ❌ |
| Delete | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| **Evidence** |
| Create | ✅ National | ✅ Region | ✅ Station | ✅ Station | ✅ Station | ❌ |
| Read | ✅ National | ✅ Region | ✅ Station | ✅ Station | ✅ Station | ✅ Station |
| Update | ✅ National | ✅ Region | ✅ Station | ❌ | ✅ Station | ❌ |
| Delete | ✅ National | ✅ Region | ❌ | ❌ | ❌ | ❌ |
| **Officers** |
| Create | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| Read | ✅ National | ✅ Region | ✅ Station | ✅ Station | ✅ Station | ✅ Station |
| Update | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| Delete | ✅ National | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Alerts** |
| Create | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| Read | ✅ National | ✅ Region | ✅ Station | ✅ Station | ❌ | ✅ Station |
| Publish | ✅ National | ✅ Region | ✅ Station | ❌ | ❌ | ❌ |
| **Config** |
| Manage | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

Legend:
- ✅ = Allowed
- ❌ = Denied
- Scope shown when applicable (national, region, station, own)

---

## Creating Custom Roles

While the 6 default roles cover most use cases, you can create custom roles:

### Example: Forensic Analyst

```typescript
const forensicAnalystRole = {
  name: 'ForensicAnalyst',
  description: 'Forensic specialists analyzing evidence',
  level: 5,
  permissions: [
    { resource: 'cases', action: 'read', scope: 'station' },
    { resource: 'persons', action: 'read', scope: 'station' },
    { resource: 'evidence', action: 'read', scope: 'national' }, // Can view all evidence
    { resource: 'evidence', action: 'update', scope: 'station' },
    { resource: 'reports', action: 'create', scope: 'station' },
  ],
};
```

### Example: Court Liaison

```typescript
const courtLiaisonRole = {
  name: 'CourtLiaison',
  description: 'Officers interfacing with court system',
  level: 4,
  permissions: [
    { resource: 'cases', action: 'read', scope: 'region' },
    { resource: 'cases', action: 'update', scope: 'station' }, // Update case status
    { resource: 'persons', action: 'read', scope: 'region' },
    { resource: 'evidence', action: 'read', scope: 'station' },
    { resource: 'reports', action: 'create', scope: 'station' },
    { resource: 'reports', action: 'export', scope: 'station' },
  ],
};
```

---

## Role Assignment

### Seed Default Roles

Default roles are created during database seeding:

```bash
cd openjustice-server
npx prisma db seed
```

### Assign Role to Officer

```typescript
// API: POST /api/v1/officers
{
  "badge": "HQ-00001",
  "name": "John Doe",
  "roleName": "Officer",  // or roleId
  "stationId": "uuid-of-station",
  "pin": "12345678"
}
```

### Change Officer Role

```typescript
// API: PATCH /api/v1/officers/:id
{
  "roleId": "uuid-of-new-role"
}
```

**Note:** Only SuperAdmin and Admin can change roles.

---

## Best Practices

### 1. Principle of Least Privilege

Assign the minimum permissions necessary for job function.

```typescript
// Good: Officer only needs station scope
{ resource: 'cases', action: 'read', scope: 'station' }

// Bad: Giving national scope unnecessarily
{ resource: 'cases', action: 'read', scope: 'national' }
```

### 2. Regular Access Reviews

Periodically review officer roles and adjust as duties change.

### 3. Separate Duties

Don't assign conflicting roles (e.g., Officer + EvidenceClerk to same person).

### 4. Audit Role Changes

All role assignments are logged in AuditLog:

```typescript
{
  entityType: 'officer',
  entityId: officerId,
  action: 'role_change',
  details: {
    oldRole: 'Officer',
    newRole: 'StationCommander'
  }
}
```

---

## API Endpoints

### Get All Roles

```
GET /api/v1/roles
```

### Get Role by ID

```
GET /api/v1/roles/:id
```

### Create Role (SuperAdmin only)

```
POST /api/v1/roles
{
  "name": "CustomRole",
  "description": "Custom role description",
  "level": 5,
  "permissions": [...]
}
```

### Update Role (SuperAdmin only)

```
PATCH /api/v1/roles/:id
```

### Delete Role (SuperAdmin only)

```
DELETE /api/v1/roles/:id
```

---

**See Also:**
- [API Reference - Roles](../04-api-reference/roles.md)
- [Architecture - RBAC & Permissions](../03-architecture/rbac-permissions.md)
- [Administration - Role Management](../05-guides/administration/role-management.md)
