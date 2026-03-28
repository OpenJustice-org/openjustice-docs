# RBAC permissions

## Introduction

OpenJustice implements **Role-Based Access Control (RBAC)** with a three-dimensional permission model: **Resource-Action-Scope**. This gives each role specific access based on what resource is targeted, what action is taken, and the geographic scope.

## Permission Model

### Three-Dimensional Structure

Every permission is defined by three components:

```typescript
interface Permission {
  resource: string;  // WHAT can be accessed
  action: string;    // HOW it can be accessed
  scope: string;     // WHERE it can be accessed
}
```

**Example:**
```json
{
  "resource": "cases",
  "action": "read",
  "scope": "station"
}
```
This permission allows **reading cases** within the **same station**.

### 1. Resources (WHAT)

Resources represent entities in the system:

| Resource | Description |
|----------|-------------|
| `cases` | Criminal cases |
| `persons` | Person records |
| `evidence` | Evidence items |
| `officers` | Police officers |
| `stations` | Police stations |
| `alerts` | Amber Alerts & Wanted Persons |
| `bgcheck` | Background checks |
| `reports` | System reports |
| `audit` | Audit logs |
| `roles` | Role management |
| `config` | System configuration |

### 2. Actions (HOW)

Actions define operations on resources:

| Action | Description |
|--------|-------------|
| `create` | Create new records |
| `read` | View existing records |
| `update` | Modify existing records |
| `delete` | Delete/deactivate records |
| `export` | Export data to files |

### 3. Scopes (WHERE)

Scopes define geographic/organizational reach:

| Scope | Level | Description |
|-------|-------|-------------|
| `own` | 1 | Only records created by the user |
| `station` | 2 | Records from user's station |
| `region` | 3 | Records from user's region (planned) |
| `national` | 4 | All records across the country |

**Scope Hierarchy:**
```
own < station < region < national
 1      2         3         4
```

A user with `station` scope can access:
- ✅ Own records (level 1)
- ✅ Station records (level 2)
- ❌ Regional records (level 3)
- ❌ National records (level 4)

## Built-in Roles

### 1. SuperAdmin (Level 1)

**Description:** Full system access for system administrators

**Permissions:** ALL (bypasses permission checks)

**Capabilities:**
- Manage all officers, stations, and roles
- Access all cases, persons, and evidence nationwide
- Configure system settings
- View all audit logs
- Manage interagency integrations

**Typical Use Case:** IT administrators, national headquarters

### 2. Admin (Level 2)

**Description:** Station-level administrators

**Permissions:**
```json
[
  { "resource": "cases", "action": "read", "scope": "national" },
  { "resource": "cases", "action": "create", "scope": "station" },
  { "resource": "cases", "action": "update", "scope": "station" },
  { "resource": "persons", "action": "read", "scope": "national" },
  { "resource": "persons", "action": "create", "scope": "station" },
  { "resource": "persons", "action": "update", "scope": "station" },
  { "resource": "evidence", "action": "read", "scope": "station" },
  { "resource": "officers", "action": "read", "scope": "station" },
  { "resource": "officers", "action": "create", "scope": "station" },
  { "resource": "officers", "action": "update", "scope": "station" },
  { "resource": "alerts", "action": "create", "scope": "station" },
  { "resource": "reports", "action": "read", "scope": "station" },
  { "resource": "reports", "action": "export", "scope": "station" }
]
```

**Typical Use Case:** Station commanders, department heads

### 3. StationCommander (Level 3)

**Description:** Officers in charge of station operations

**Permissions:**
```json
[
  { "resource": "cases", "action": "read", "scope": "station" },
  { "resource": "cases", "action": "create", "scope": "station" },
  { "resource": "cases", "action": "update", "scope": "station" },
  { "resource": "persons", "action": "read", "scope": "station" },
  { "resource": "persons", "action": "create", "scope": "station" },
  { "resource": "evidence", "action": "read", "scope": "station" },
  { "resource": "evidence", "action": "create", "scope": "station" },
  { "resource": "officers", "action": "read", "scope": "station" },
  { "resource": "alerts", "action": "create", "scope": "station" },
  { "resource": "reports", "action": "read", "scope": "station" }
]
```

**Typical Use Case:** Station OICs (Officers in Charge)

### 4. Officer (Level 4)

**Description:** Regular field officers

**Permissions:**
```json
[
  { "resource": "cases", "action": "read", "scope": "station" },
  { "resource": "cases", "action": "create", "scope": "own" },
  { "resource": "cases", "action": "update", "scope": "own" },
  { "resource": "persons", "action": "read", "scope": "station" },
  { "resource": "persons", "action": "create", "scope": "own" },
  { "resource": "evidence", "action": "read", "scope": "station" },
  { "resource": "evidence", "action": "create", "scope": "own" },
  { "resource": "bgcheck", "action": "create", "scope": "own" },
  { "resource": "alerts", "action": "read", "scope": "station" }
]
```

**Typical Use Case:** Detectives, patrol officers, investigators

### 5. EvidenceClerk (Level 5)

**Description:** Officers managing evidence storage

**Permissions:**
```json
[
  { "resource": "evidence", "action": "read", "scope": "station" },
  { "resource": "evidence", "action": "update", "scope": "station" },
  { "resource": "cases", "action": "read", "scope": "station" },
  { "resource": "persons", "action": "read", "scope": "station" }
]
```

**Typical Use Case:** Evidence room staff

### 6. Viewer (Level 6)

**Description:** Read-only access for auditors, analysts

**Permissions:**
```json
[
  { "resource": "cases", "action": "read", "scope": "national" },
  { "resource": "persons", "action": "read", "scope": "national" },
  { "resource": "evidence", "action": "read", "scope": "national" },
  { "resource": "reports", "action": "read", "scope": "national" },
  { "resource": "audit", "action": "read", "scope": "national" }
]
```

**Typical Use Case:** Internal affairs, auditors, analysts

## Permission Checking

### Backend (NestJS)

**Decorator-Based Authorization:**
```typescript
@Controller('cases')
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class CasesController {
  @Post()
  @Permissions({ resource: 'cases', action: 'create', scope: 'station' })
  async create(@Body() dto: CreateCaseDto, @CurrentUser() user: JwtPayload) {
    return this.casesService.create(dto, user.id);
  }

  @Patch(':id')
  @Permissions({ resource: 'cases', action: 'update', scope: 'own' })
  async update(
    @Param('id') id: string,
    @Body() dto: UpdateCaseDto,
    @CurrentUser() user: JwtPayload,
  ) {
    return this.casesService.update(id, dto, user.id);
  }

  @Delete(':id')
  @Permissions({ resource: 'cases', action: 'delete', scope: 'station' })
  async delete(@Param('id') id: string, @CurrentUser() user: JwtPayload) {
    return this.casesService.delete(id, user.id);
  }
}
```

**PermissionsGuard Implementation:**
```typescript
@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const required = this.reflector.getAllAndOverride<RequiredPermission>(
      PERMISSIONS_KEY,
      [context.getHandler(), context.getClass()],
    );

    if (!required) return true;

    const { user } = context.switchToHttp().getRequest();
    if (!user) throw new ForbiddenException('No authenticated user');

    // SuperAdmin (level 1) has all permissions
    if (user.roleLevel === 1) return true;

    const hasPermission = this.checkPermission(user, required);
    if (!hasPermission) {
      throw new ForbiddenException(
        `Insufficient permissions: ${required.resource}.${required.action} with ${required.scope} scope required`,
      );
    }

    return true;
  }

  private checkPermission(user: any, required: RequiredPermission): boolean {
    const permission = user.permissions.find(
      (p: any) =>
        p.resource === required.resource && p.action === required.action,
    );

    if (!permission) return false;

    return this.isScopeSufficient(permission.scope, required.scope);
  }

  private isScopeSufficient(userScope: string, requiredScope: string): boolean {
    const SCOPE_HIERARCHY = { own: 1, station: 2, region: 3, national: 4 };
    return (
      (SCOPE_HIERARCHY[userScope] || 0) >= (SCOPE_HIERARCHY[requiredScope] || 0)
    );
  }
}
```

### Frontend (React)

**Component-Level Protection:**
```typescript
import { useAuth } from '@/lib/auth-context';
import { hasPermission } from '@/lib/permissions';

function CaseActions({ caseId }) {
  const { user } = useAuth();

  return (
    <div>
      {hasPermission(user.permissions, 'cases', 'update', 'own') && (
        <Button onClick={() => editCase(caseId)}>Edit</Button>
      )}

      {hasPermission(user.permissions, 'cases', 'delete', 'station') && (
        <Button variant="destructive" onClick={() => deleteCase(caseId)}>
          Delete
        </Button>
      )}

      {hasPermission(user.permissions, 'reports', 'export', 'station') && (
        <Button onClick={() => exportCase(caseId)}>Export</Button>
      )}
    </div>
  );
}
```

**Protected Component Wrapper:**
```typescript
function Protected({
  resource,
  action,
  scope = 'own',
  children,
  fallback = null,
}: {
  resource: string;
  action: string;
  scope?: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const { user } = useAuth();

  if (!user || !hasPermission(user.permissions, resource, action, scope)) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
}

// Usage
<Protected resource="cases" action="delete" scope="station">
  <Button variant="destructive">Delete Case</Button>
</Protected>
```

## Scope Filtering

### Building Query Filters

**Helper Function:**
```typescript
export function buildScopeFilter(
  user: JwtPayload,
  resource: string,
  action: string,
): Record<string, any> {
  if (!user) return { id: null }; // No access

  // SuperAdmin or national scope
  if (user.roleLevel === 1) return {};

  const scope = getEffectiveScope(user, resource, action);
  if (!scope) return { id: null }; // No permission

  if (scope === 'national') return {};
  if (scope === 'station') return { stationId: user.stationId };
  if (scope === 'own') return { officerId: user.id };
  if (scope === 'region') {
    // Planned: return { station: { region: user.station.region } };
    return { stationId: user.stationId }; // Fallback to station
  }

  return { id: null }; // Default deny
}

function getEffectiveScope(
  user: JwtPayload,
  resource: string,
  action: string,
): string | null {
  const perm = user.permissions?.find(
    (p: any) => p.resource === resource && p.action === action,
  );
  return perm?.scope || null;
}
```

**Usage in Service:**
```typescript
async findAll(filters: CaseFilters, user: JwtPayload) {
  // Apply scope-based filter
  const scopeFilter = buildScopeFilter(user, 'cases', 'read');

  const where = {
    ...filters,
    ...scopeFilter, // Automatically restricts by user's scope
  };

  return this.casesRepository.findAll(where);
}
```

## Permission Matrix

| Role | Cases (Read) | Cases (Create) | Cases (Update) | Cases (Delete) | Evidence (Create) | Officers (Manage) |
|------|-------------|----------------|----------------|----------------|-------------------|-------------------|
| **SuperAdmin** | National | National | National | National | National | National |
| **Admin** | National | Station | Station | ❌ | ❌ | Station |
| **StationCommander** | Station | Station | Station | ❌ | Station | ❌ |
| **Officer** | Station | Own | Own | ❌ | Own | ❌ |
| **EvidenceClerk** | Station | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Viewer** | National | ❌ | ❌ | ❌ | ❌ | ❌ |

## Custom Role Creation

### Creating a Custom Role

```typescript
async createRole(data: {
  name: string;
  description: string;
  level: number;
  permissions: Permission[];
}) {
  // Validate unique level
  const existing = await this.prisma.role.findUnique({
    where: { level: data.level },
  });

  if (existing) {
    throw new BadRequestException(`Role level ${data.level} already exists`);
  }

  // Create role with permissions
  return this.prisma.role.create({
    data: {
      name: data.name,
      description: data.description,
      level: data.level,
      permissions: {
        connectOrCreate: data.permissions.map((p) => ({
          where: {
            resource_action_scope: {
              resource: p.resource,
              action: p.action,
              scope: p.scope,
            },
          },
          create: {
            resource: p.resource,
            action: p.action,
            scope: p.scope,
          },
        })),
      },
    },
    include: { permissions: true },
  });
}
```

## Security Best Practices

1. **Principle of Least Privilege:** Grant minimum permissions needed
2. **Default Deny:** Deny access unless explicitly permitted
3. **Scope Enforcement:** Always filter queries by user's scope
4. **Audit All Changes:** Log permission changes and role assignments
5. **Regular Reviews:** Audit role assignments quarterly
6. **No Hardcoded Permissions:** Use decorators and database-driven RBAC

## Next Steps

- [Authentication Flow](./authentication-flow.md)
- [Dual-Channel Field Tools](./dual-channel-field-tools.md)
- [Security Hardening](../05-operational-guides/security-hardening.md)
