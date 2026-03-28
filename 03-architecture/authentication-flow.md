# Authentication flow

## Introduction

OpenJustice uses **JWT (JSON Web Token)** authentication with **PIN-based login** instead of traditional passwords. This design is optimized for African law enforcement contexts where officers need quick access with memorable credentials.

## Authentication Architecture

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Client    │         │   Backend   │         │  Database   │
│  (Browser)  │         │   (NestJS)  │         │ (PostgreSQL)│
└──────┬──────┘         └──────┬──────┘         └──────┬──────┘
       │                       │                       │
       │ 1. POST /auth/login   │                       │
       │   { badge, pin }      │                       │
       ├──────────────────────▶│                       │
       │                       │ 2. Find officer       │
       │                       ├──────────────────────▶│
       │                       │◀──────────────────────┤
       │                       │ 3. Verify PIN (Argon2)│
       │                       │                       │
       │                       │ 4. Generate JWT       │
       │                       │    (15 min expiry)    │
       │◀──────────────────────┤                       │
       │   { accessToken, ... }│                       │
       │                       │ 5. Update lastLogin   │
       │                       ├──────────────────────▶│
       │                       │                       │
       │ 6. Store token        │                       │
       │    localStorage       │                       │
       │                       │                       │
       │ 7. GET /cases         │                       │
       │    Authorization:     │                       │
       │    Bearer {token}     │                       │
       ├──────────────────────▶│                       │
       │                       │ 8. Validate JWT       │
       │                       │    (Passport strategy)│
       │                       │                       │
       │                       │ 9. Check RBAC         │
       │                       │    permissions        │
       │                       │                       │
       │◀──────────────────────┤                       │
       │   { data: [...] }     │                       │
       └───────────────────────┴───────────────────────┘
```

## PIN-Based Authentication

### Why PIN Instead of Password?

1. **Memorability:** 6-8 digit PINs are easier to remember than complex passwords
2. **Speed:** Quick entry in field situations
3. **Cultural Fit:** Familiar format (like mobile banking PINs)
4. **Multi-Factor Friendly:** Easy to combine with biometrics or TOTP

### PIN Requirements

- **Length:** 6-8 digits (configurable)
- **Complexity:** Must not be sequential (123456) or repetitive (111111)
- **Expiry:** 90 days default (configurable)
- **History:** Cannot reuse last 5 PINs (planned)

### PIN Storage

**Hashing with Argon2id:**
```typescript
import * as argon2 from 'argon2';

export async function hashPin(pin: string): Promise<string> {
  return argon2.hash(pin, {
    type: argon2.argon2id,
    memoryCost: 65536,  // 64 MB
    timeCost: 3,        // 3 iterations
    parallelism: 4,     // 4 threads
  });
}

export async function verifyPin(pin: string, hash: string): Promise<boolean> {
  try {
    return await argon2.verify(hash, pin);
  } catch (error) {
    return false;
  }
}
```

**Why Argon2id?**
- Winner of Password Hashing Competition (2015)
- Resistant to GPU/ASIC attacks
- Configurable memory and time costs
- More secure than bcrypt or PBKDF2

## Login Flow

### 1. Client Submits Credentials

```typescript
// Frontend
const login = async (badge: string, pin: string) => {
  const response = await fetch('/api/auth/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ badge, pin }),
  });

  if (!response.ok) {
    throw new Error('Login failed');
  }

  const { accessToken, officer } = await response.json();
  localStorage.setItem('token', accessToken);
  return officer;
};
```

### 2. Backend Validates Credentials

```typescript
// auth.service.ts
async login(badge: string, pin: string, ipAddress?: string, userAgent?: string) {
  // 1. Find officer by badge
  const officer = await this.prisma.officer.findUnique({
    where: { badge },
    include: {
      role: { include: { permissions: true } },
      station: true,
    },
  });

  if (!officer) {
    await this.logFailedLogin(null, badge, 'Officer not found', ipAddress);
    throw new UnauthorizedException('Invalid credentials');
  }

  // 2. Check if account is active
  if (!officer.active) {
    await this.logFailedLogin(officer.id, badge, 'Account deactivated', ipAddress);
    throw new UnauthorizedException('Account is deactivated');
  }

  // 3. Check if account is locked
  if (officer.lockedUntil && officer.lockedUntil > new Date()) {
    await this.logFailedLogin(officer.id, badge, 'Account locked', ipAddress);
    throw new UnauthorizedException('Account is locked. Try again later.');
  }

  // 4. Check PIN expiry (90 days)
  const pinExpiryDays = this.config.get<number>('auth.pinExpiryDays', 90);
  const daysSincePinChange = Math.floor(
    (Date.now() - officer.pinChangedAt.getTime()) / (1000 * 60 * 60 * 24),
  );
  if (daysSincePinChange > pinExpiryDays) {
    await this.logFailedLogin(officer.id, badge, 'PIN expired', ipAddress);
    throw new UnauthorizedException('PIN has expired. Please reset your PIN.');
  }

  // 5. Verify PIN with Argon2id
  const isValid = await verifyPin(pin, officer.pinHash);
  if (!isValid) {
    await this.handleFailedLogin(officer.id, badge, ipAddress, userAgent);
    throw new UnauthorizedException('Invalid credentials');
  }

  // 6. Reset failed attempts and update last login
  await this.prisma.officer.update({
    where: { id: officer.id },
    data: {
      failedAttempts: 0,
      lockedUntil: null,
      lastLogin: new Date(),
    },
  });

  // 7. Build JWT payload
  const permissions = officer.role.permissions.map((p) => ({
    resource: p.resource,
    action: p.action,
    scope: p.scope,
  }));

  const payload: JwtPayload = {
    sub: officer.id,
    badge: officer.badge,
    role: officer.role.name,
    roleLevel: officer.role.level,
    stationId: officer.stationId,
    permissions,
  };

  // 8. Generate JWT (15-minute expiry)
  const accessToken = this.jwtService.sign(payload);

  // 9. Audit success
  await this.logAudit(officer.id, 'login', true, { badge }, ipAddress, userAgent);

  return {
    accessToken,
    officer: {
      id: officer.id,
      badge: officer.badge,
      name: officer.name,
      role: officer.role.name,
      station: officer.station,
      permissions,
    },
  };
}
```

### 3. Account Lockout Mechanism

```typescript
private async handleFailedLogin(
  officerId: string,
  badge: string,
  ipAddress?: string,
  userAgent?: string,
) {
  const officer = await this.prisma.officer.findUnique({
    where: { id: officerId },
    select: { failedAttempts: true },
  });

  const newFailedAttempts = (officer?.failedAttempts || 0) + 1;
  const lockThreshold = 5;

  if (newFailedAttempts >= lockThreshold) {
    // Lock account for 15 minutes
    const lockedUntil = new Date(Date.now() + 15 * 60 * 1000);

    await this.prisma.officer.update({
      where: { id: officerId },
      data: {
        failedAttempts: newFailedAttempts,
        lockedUntil,
      },
    });

    await this.logAudit(
      officerId,
      'login',
      false,
      { badge, reason: 'Account locked due to multiple failed attempts' },
      ipAddress,
      userAgent,
    );
  } else {
    await this.prisma.officer.update({
      where: { id: officerId },
      data: { failedAttempts: newFailedAttempts },
    });

    await this.logAudit(
      officerId,
      'login',
      false,
      { badge, reason: 'Invalid PIN', attempt: newFailedAttempts },
      ipAddress,
      userAgent,
    );
  }
}
```

## JWT Structure

### Token Payload

```json
{
  "sub": "officer-uuid",
  "badge": "HQ-0001",
  "role": "Officer",
  "roleLevel": 4,
  "stationId": "station-uuid",
  "permissions": [
    { "resource": "cases", "action": "read", "scope": "station" },
    { "resource": "cases", "action": "create", "scope": "station" },
    { "resource": "persons", "action": "read", "scope": "station" }
  ],
  "iat": 1707571200,
  "exp": 1707572100
}
```

### Token Expiry

- **Access Token:** 15 minutes (short-lived for security)
- **Refresh Token:** Not implemented (planned for Phase 8)

### Token Storage

**Frontend:**
```typescript
// Store in localStorage (consider httpOnly cookies for production)
localStorage.setItem('token', accessToken);

// Attach to all API requests
const headers = {
  'Authorization': `Bearer ${localStorage.getItem('token')}`,
};
```

## JWT Validation

### Passport JWT Strategy

```typescript
// strategies/jwt.strategy.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

export interface JwtPayload {
  sub: string;
  badge: string;
  role: string;
  roleLevel: number;
  stationId: string;
  permissions: Array<{
    resource: string;
    action: string;
    scope: string;
  }>;
}

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.get<string>('JWT_SECRET'),
    });
  }

  async validate(payload: JwtPayload): Promise<JwtPayload> {
    // Payload is automatically validated by Passport
    // Additional checks can be added here
    return {
      id: payload.sub,
      badge: payload.badge,
      role: payload.role,
      roleLevel: payload.roleLevel,
      stationId: payload.stationId,
      permissions: payload.permissions,
    };
  }
}
```

### Guards

**JWT Authentication Guard:**
```typescript
// guards/jwt-auth.guard.ts
import { Injectable, ExecutionContext } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import { Reflector } from '@nestjs/core';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    // Allow @Public() decorated endpoints to bypass authentication
    const isPublic = this.reflector.getAllAndOverride<boolean>('isPublic', [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      return true;
    }

    return super.canActivate(context);
  }
}
```

**RBAC Permissions Guard:**
```typescript
// guards/permissions.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from '@nestjs/common';
import { Reflector } from '@nestjs/core';

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const required = this.reflector.get('permissions', context.getHandler());
    if (!required) return true;

    const { user } = context.switchToHttp().getRequest();
    if (!user) throw new ForbiddenException('No authenticated user');

    // SuperAdmin (level 1) has all permissions
    if (user.roleLevel === 1) return true;

    const hasPermission = user.permissions.some(
      (p) =>
        p.resource === required.resource &&
        p.action === required.action &&
        this.isScopeSufficient(p.scope, required.scope),
    );

    if (!hasPermission) {
      throw new ForbiddenException(
        `Insufficient permissions: ${required.resource}.${required.action} with ${required.scope} scope required`,
      );
    }

    return true;
  }

  private isScopeSufficient(userScope: string, requiredScope: string): boolean {
    const hierarchy = { own: 1, station: 2, region: 3, national: 4 };
    return (hierarchy[userScope] || 0) >= (hierarchy[requiredScope] || 0);
  }
}
```

## Protected Endpoints

### Controller Usage

```typescript
@Controller('cases')
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class CasesController {
  @Get()
  @Permissions({ resource: 'cases', action: 'read', scope: 'station' })
  async findAll(@CurrentUser() user: JwtPayload) {
    return this.casesService.findAll(user);
  }

  @Post()
  @Permissions({ resource: 'cases', action: 'create', scope: 'station' })
  async create(@Body() dto: CreateCaseDto, @CurrentUser() user: JwtPayload) {
    return this.casesService.create(dto, user.id);
  }
}
```

### Public Endpoints

```typescript
@Controller('auth')
export class AuthController {
  @Post('login')
  @Public()  // Bypass JWT authentication
  async login(@Body() dto: LoginDto) {
    return this.authService.login(dto.badge, dto.pin);
  }
}
```

## PIN Management

### Change PIN (Authenticated)

```typescript
@Post('change-pin')
@UseGuards(JwtAuthGuard)
async changePin(@Body() dto: ChangePinDto, @CurrentUser() user: JwtPayload) {
  await this.authService.changePin(user.id, dto.oldPin, dto.newPin);
  return { message: 'PIN changed successfully' };
}
```

```typescript
async changePin(officerId: string, oldPin: string, newPin: string) {
  const officer = await this.prisma.officer.findUnique({
    where: { id: officerId },
  });

  // Verify old PIN
  const isValid = await verifyPin(oldPin, officer.pinHash);
  if (!isValid) {
    throw new UnauthorizedException('Current PIN is incorrect');
  }

  // Validate new PIN
  if (!/^\d{6,8}$/.test(newPin)) {
    throw new BadRequestException('PIN must be 6-8 digits');
  }

  if (/^(\d)\1+$/.test(newPin)) {
    throw new BadRequestException('PIN cannot be all the same digit');
  }

  if (/01234|12345|23456|34567|45678|56789/.test(newPin)) {
    throw new BadRequestException('PIN cannot be sequential');
  }

  // Hash and update
  const newPinHash = await hashPin(newPin);
  await this.prisma.officer.update({
    where: { id: officerId },
    data: {
      pinHash: newPinHash,
      pinChangedAt: new Date(),
    },
  });

  // Audit
  await this.auditService.logAction({
    entityType: 'officer',
    entityId: officerId,
    officerId,
    action: 'change_pin',
    success: true,
  });
}
```

### Reset PIN (Admin)

```typescript
@Post('reset-pin/:id')
@UseGuards(JwtAuthGuard, PermissionsGuard)
@Permissions({ resource: 'officers', action: 'update', scope: 'station' })
async resetPin(@Param('id') id: string, @CurrentUser() admin: JwtPayload) {
  const tempPin = await this.authService.resetPin(id, admin.id);
  return { tempPin };
}
```

## Multi-Factor Authentication (MFA)

### TOTP Setup (Planned)

```typescript
async enableMFA(officerId: string) {
  const secret = speakeasy.generateSecret({
    name: `OpenJustice (${officer.badge})`,
    issuer: 'OpenJustice',
  });

  // Generate backup codes
  const backupCodes = Array.from({ length: 10 }, () =>
    crypto.randomBytes(4).toString('hex').toUpperCase(),
  );

  await this.prisma.officer.update({
    where: { id: officerId },
    data: {
      mfaSecret: secret.base32,
      mfaBackupCodes: backupCodes,
      mfaEnabled: false, // Enabled after verification
    },
  });

  return {
    qrCode: secret.otpauth_url,
    backupCodes,
  };
}
```

## Security Best Practices

1. **Short-Lived Tokens:** 15-minute expiry reduces window of compromise
2. **Argon2id Hashing:** Industry-standard password hashing
3. **Account Lockout:** 5 failed attempts = 15-minute lock
4. **PIN Expiry:** Force change every 90 days
5. **Audit Logging:** Track all authentication events
6. **HTTPS Only:** Never transmit credentials over HTTP
7. **No Token in URL:** Always use Authorization header

## Session Management

### Session Storage (Database)

```prisma
model Session {
  id           String   @id @default(uuid())
  sessionToken String   @unique
  officerId    String
  officer      Officer  @relation(fields: [officerId], references: [id], onDelete: Cascade)
  deviceInfo   Json?
  expiresAt    DateTime
  createdAt    DateTime @default(now())
}
```

**Usage (Planned for Refresh Tokens):**
```typescript
await this.prisma.session.create({
  data: {
    sessionToken: refreshToken,
    officerId: officer.id,
    deviceInfo: { userAgent, ipAddress },
    expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000), // 7 days
  },
});
```

## Next Steps

- [RBAC Permissions](./rbac-permissions.md)
- [Dual-Channel Field Tools](./dual-channel-field-tools.md)
- [Security Best Practices](../05-operational-guides/security-hardening.md)
