# Roles API

Manage roles and permissions in the RBAC system.

## Base Path

```
/api/v1/roles
```

## Endpoints

### GET /roles

List all roles with their permissions.

**Authentication:** Required
**Permissions:** `officers:read:station`

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": [
    {
      "id": "role-uuid",
      "name": "SuperAdmin",
      "level": 1,
      "description": "System administrator with full access",
      "permissions": [
        {
          "id": "perm-uuid",
          "resource": "cases",
          "action": "create",
          "scope": "national"
        }
      ],
      "officerCount": 5,
      "createdAt": "2025-01-01T00:00:00Z"
    }
  ]
}
```

---

### GET /roles/:id

Get a specific role by ID with full permission details.

**Authentication:** Required
**Permissions:** `officers:read:station`

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "role-uuid",
    "name": "Officer",
    "level": 4,
    "description": "Standard police officer",
    "permissions": [
      {
        "id": "perm-uuid",
        "resource": "cases",
        "action": "read",
        "scope": "station"
      }
    ],
    "officerCount": 150,
    "createdAt": "2025-01-01T00:00:00Z",
    "updatedAt": "2025-02-10T10:00:00Z"
  }
}
```

---

### POST /roles

Create a new custom role.

**Authentication:** Required
**Permissions:** `officers:create:national` (SuperAdmin/Admin only)

**Request:**

```json
{
  "name": "Detective",
  "level": 3,
  "description": "Criminal investigation specialist",
  "permissionIds": [
    "perm-uuid-1",
    "perm-uuid-2"
  ]
}
```

**Success Response (201 Created):**

```json
{
  "success": true,
  "data": {
    "id": "new-role-uuid",
    "name": "Detective",
    "level": 3,
    "description": "Criminal investigation specialist",
    "permissions": [],
    "createdAt": "2025-02-10T15:00:00Z"
  }
}
```

---

### PATCH /roles/:id

Update role details (name, description, level).

**Authentication:** Required
**Permissions:** `officers:update:national`

**Request:**

```json
{
  "name": "Senior Detective",
  "description": "Lead criminal investigation specialist",
  "level": 2
}
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "role-uuid",
    "name": "Senior Detective",
    "level": 2,
    "description": "Lead criminal investigation specialist",
    "updatedAt": "2025-02-10T16:00:00Z"
  }
}
```

---

### DELETE /roles/:id

Delete a role (only if no officers are assigned).

**Authentication:** Required
**Permissions:** `officers:delete:national`

**Success Response (200 OK):**

```json
{
  "success": true,
  "message": "Role deleted successfully"
}
```

**Error Responses:**

- `400 Bad Request` - Role has assigned officers
- `403 Forbidden` - Cannot delete system roles

---

### POST /roles/:id/permissions

Add permissions to a role.

**Authentication:** Required
**Permissions:** `officers:update:national`

**Request:**

```json
{
  "permissionIds": [
    "perm-uuid-3",
    "perm-uuid-4"
  ]
}
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "role-uuid",
    "name": "Detective",
    "permissions": [
      {
        "id": "perm-uuid-3",
        "resource": "evidence",
        "action": "create",
        "scope": "station"
      }
    ]
  }
}
```

---

### DELETE /roles/:id/permissions

Remove permissions from a role.

**Authentication:** Required
**Permissions:** `officers:update:national`

**Request:**

```json
{
  "permissionIds": [
    "perm-uuid-1"
  ]
}
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "message": "Permissions removed successfully"
}
```

---

### PUT /roles/:id/permissions

Replace all permissions on a role (destructive).

**Authentication:** Required
**Permissions:** `officers:update:national`

**Request:**

```json
{
  "permissionIds": [
    "perm-uuid-1",
    "perm-uuid-2",
    "perm-uuid-3"
  ]
}
```

**Success Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "id": "role-uuid",
    "permissions": [...]
  }
}
```

---

### POST /roles/:id/clone

Clone an existing role with all its permissions.

**Authentication:** Required
**Permissions:** `officers:create:national`

**Request:**

```json
{
  "name": "Junior Detective"
}
```

**Success Response (201 Created):**

```json
{
  "success": true,
  "data": {
    "id": "new-role-uuid",
    "name": "Junior Detective",
    "level": 4,
    "permissions": [...],
    "createdAt": "2025-02-10T17:00:00Z"
  }
}
```

---

## Permission Structure

Permissions control access to resources:

```json
{
  "id": "perm-uuid",
  "resource": "cases",
  "action": "read",
  "scope": "station"
}
```

### Resources

- `cases` - Case management
- `persons` - Person records
- `evidence` - Evidence tracking
- `officers` - Officer management
- `stations` - Station management
- `alerts` - Amber alerts and wanted persons
- `bgcheck` - Background checks
- `reports` - Report generation
- `agencies` - Interagency management (admin only)

### Actions

- `create` - Create new records
- `read` - View records
- `update` - Modify records
- `delete` - Delete records
- `export` - Export data

### Scopes

- `own` - Only records created by/assigned to the officer
- `station` - Records within officer's station
- `region` - Records within officer's region
- `national` - All records system-wide

---

## Default Roles

The system includes 6 default roles:

| Role | Level | Description |
|------|-------|-------------|
| SuperAdmin | 1 | Full system access |
| Admin | 2 | Administrative access |
| StationCommander | 3 | Station-level management |
| Officer | 4 | Standard officer access |
| EvidenceClerk | 5 | Evidence management only |
| Viewer | 6 | Read-only access |

Default roles cannot be deleted.

---

## Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `ROLE_HAS_OFFICERS` | 400 | Cannot delete role with assigned officers |
| `CANNOT_MODIFY_SYSTEM_ROLE` | 403 | System roles are protected |
| `INVALID_ROLE_LEVEL` | 400 | Role level must be 1-6 |
| `ROLE_NAME_EXISTS` | 409 | Role name already in use |
