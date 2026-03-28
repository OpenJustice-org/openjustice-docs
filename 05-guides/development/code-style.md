# Code style guide

Coding standards, conventions, and best practices for OpenJustice.

## Overview

Consistent code style improves readability and collaboration. OpenJustice enforces style through:

- **ESLint:** Static code analysis
- **Prettier:** Automatic code formatting
- **TypeScript:** Type checking and conventions

## Tooling

### ESLint Configuration

**eslint.config.mjs:**

```javascript
import eslint from '@eslint/js';
import eslintPluginPrettierRecommended from 'eslint-plugin-prettier/recommended';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  {
    ignores: ['eslint.config.mjs'],
  },
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  eslintPluginPrettierRecommended,
  {
    languageOptions: {
      globals: {
        ...globals.node,
        ...globals.jest,
      },
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
  {
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
      '@typescript-eslint/no-floating-promises': 'warn',
      '@typescript-eslint/no-unsafe-argument': 'warn',
      'prettier/prettier': ['error', { endOfLine: 'auto' }],
    },
  },
);
```

### Prettier Configuration

**.prettierrc:**

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

### Running Linters

```bash
# Lint all files
npm run lint

# Fix auto-fixable issues
npm run lint -- --fix

# Format all files
npm run format
```

## TypeScript Conventions

### Type Annotations

Always use explicit types for function parameters and return values:

```typescript
// ✅ Good
async findById(id: string): Promise<Vehicle | null> {
  return this.prisma.vehicle.findUnique({ where: { id } });
}

// ❌ Bad - Missing return type
async findById(id: string) {
  return this.prisma.vehicle.findUnique({ where: { id } });
}
```

### Interface vs Type

**Use `interface` for:**
- Object shapes
- Class contracts
- Extending/implementing

```typescript
interface CreateVehicleDto {
  registrationNumber: string;
  make: string;
  model: string;
}

interface VehicleRepository {
  findById(id: string): Promise<Vehicle | null>;
  create(data: CreateVehicleDto): Promise<Vehicle>;
}
```

**Use `type` for:**
- Unions
- Intersections
- Aliases

```typescript
type VehicleStatus = 'active' | 'stolen' | 'recovered' | 'impounded';

type VehicleWithOwner = Vehicle & { owner: Person };

type FilterOperator = 'eq' | 'ne' | 'gt' | 'lt' | 'in';
```

### Avoiding `any`

Minimize use of `any`. When necessary, document why:

```typescript
// ✅ Acceptable - Generic type parameter
function processData<T>(data: T): T {
  return data;
}

// ✅ Acceptable - Third-party untyped library
const result: any = legacyLibrary.doSomething(); // TODO: Add types when library updates

// ❌ Bad - Lazy typing
function calculate(input: any): any {
  return input * 2;
}

// ✅ Better
function calculate(input: number): number {
  return input * 2;
}
```

### Null vs Undefined

**Prefer `null` for:**
- Explicit absence of value
- Database nullable fields
- API responses

```typescript
// ✅ Good
async findById(id: string): Promise<Vehicle | null> {
  const vehicle = await this.prisma.vehicle.findUnique({ where: { id } });
  return vehicle; // Returns null if not found
}
```

**Use `undefined` for:**
- Optional parameters
- Missing object properties

```typescript
// ✅ Good
interface VehicleFilters {
  status?: string; // undefined if not provided
  search?: string;
}
```

### Type Imports

Use `import type` for type-only imports with `isolatedModules`:

```typescript
// ✅ Good
import type { Officer } from '@prisma/client';
import type { Request } from 'express';

// ❌ Bad with isolatedModules
import { Officer } from '@prisma/client'; // Runtime import for type
```

## Naming Conventions

### Files and Directories

```
// Modules
modules/vehicles/vehicles.module.ts
modules/cases/cases.service.ts

// DTOs
dto/create-vehicle.dto.ts
dto/vehicle-filters.dto.ts

// Tests
vehicles.service.spec.ts
vehicles.e2e-spec.ts

// Configuration
config/database.config.ts
config/jwt.config.ts
```

**Rules:**
- Use **kebab-case** for file names
- Match file name to primary export: `VehiclesService` → `vehicles.service.ts`
- Suffix purpose: `.module.ts`, `.service.ts`, `.dto.ts`, `.spec.ts`

### Classes and Interfaces

```typescript
// Classes - PascalCase
class VehiclesService {}
class CreateVehicleDto {}
class BaseRepository {}

// Interfaces - PascalCase with 'I' prefix (optional)
interface VehicleRepository {}
interface IVehicleRepository {} // Alternative with prefix

// Abstract classes - PascalCase with 'Abstract' prefix
abstract class AbstractService {}
```

### Variables and Functions

```typescript
// Variables - camelCase
const vehicleCount = 10;
let isActive = true;
const registrationNumber = 'ABC-123';

// Constants - UPPER_SNAKE_CASE
const MAX_UPLOAD_SIZE = 10_000_000;
const DEFAULT_PAGE_SIZE = 20;
const API_VERSION = 'v1';

// Functions/Methods - camelCase with verb prefix
async findById(id: string) {}
async createVehicle(dto: CreateVehicleDto) {}
validateRegistrationNumber(value: string) {}
isValidStatus(status: string) {}
```

### Boolean Variables

Prefix with `is`, `has`, `should`, `can`:

```typescript
// ✅ Good
const isActive = true;
const hasOwner = vehicle.ownerId !== null;
const shouldNotify = status === 'stolen';
const canUpdate = permissions.includes('update');

// ❌ Bad
const active = true;
const owner = vehicle.ownerId !== null;
```

### Enums

```typescript
// PascalCase for enum, UPPER_CASE for values
enum VehicleStatus {
  ACTIVE = 'active',
  STOLEN = 'stolen',
  RECOVERED = 'recovered',
  IMPOUNDED = 'impounded',
}

// Usage
const status = VehicleStatus.ACTIVE;
```

## Code Organization

### Import Order

Organize imports in this order:

```typescript
// 1. Node built-ins
import { readFileSync } from 'fs';
import { join } from 'path';

// 2. External libraries
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

// 3. Internal modules (absolute paths)
import { PrismaService } from '../../common/database/prisma.service';
import { VehiclesRepository } from './vehicles.repository';

// 4. Types (separate group)
import type { Vehicle } from '@prisma/client';
import type { CreateVehicleDto } from './dto/create-vehicle.dto';

// 5. Relative imports
import { formatDate } from './utils';
```

### Class Member Order

```typescript
@Injectable()
export class VehiclesService {
  // 1. Logger (if used)
  private readonly logger = new Logger(VehiclesService.name);

  // 2. Constructor
  constructor(
    private readonly vehiclesRepository: VehiclesRepository,
    private readonly prisma: PrismaService,
  ) {}

  // 3. Public methods (alphabetical)
  async create(dto: CreateVehicleDto) {}
  async delete(id: string) {}
  async findAll(filters: VehicleFiltersDto) {}
  async findById(id: string) {}
  async update(id: string, dto: UpdateVehicleDto) {}

  // 4. Private methods (alphabetical)
  private buildFilters(dto: VehicleFiltersDto) {}
  private logAudit(action: string, details: any) {}
  private validateYear(year: number) {}
}
```

### File Length

Keep files focused and manageable:

- **Services:** < 300 lines
- **Controllers:** < 200 lines
- **Repositories:** < 250 lines
- **DTOs:** < 100 lines

If exceeding limits, consider splitting into multiple files.

## Function Design

### Function Length

Keep functions short and focused:

```typescript
// ✅ Good - Single responsibility
async createVehicle(dto: CreateVehicleDto, officerId: string) {
  await this.validateVehicle(dto);
  const vehicle = await this.vehiclesRepository.create(dto);
  await this.logAudit(officerId, 'create', vehicle.id);
  return vehicle;
}

// ❌ Bad - Too long and complex
async createVehicle(dto: CreateVehicleDto, officerId: string) {
  // 100+ lines of validation, creation, logging, notifications...
}
```

### Parameters

Limit function parameters (max 4-5):

```typescript
// ✅ Good - Object parameter
async findAll(filters: VehicleFiltersDto, pagination: PaginationDto) {
  // ...
}

// ❌ Bad - Too many parameters
async findAll(
  status?: string,
  search?: string,
  page?: number,
  limit?: number,
  sortBy?: string,
  sortOrder?: string,
) {
  // ...
}
```

### Return Types

Always specify return types:

```typescript
// ✅ Good
async findById(id: string): Promise<Vehicle | null> {
  return this.vehiclesRepository.findById(id);
}

// ❌ Bad
async findById(id: string) {
  return this.vehiclesRepository.findById(id);
}
```

## Error Handling

### Use Custom Exceptions

```typescript
import { NotFoundException, ConflictException, BadRequestException } from '@nestjs/common';

// ✅ Good
if (!vehicle) {
  throw new NotFoundException(`Vehicle not found: ${id}`);
}

if (existingVehicle) {
  throw new ConflictException(`Registration number ${dto.registrationNumber} already exists`);
}

if (year < 1900 || year > 2026) {
  throw new BadRequestException(`Invalid year: ${year}`);
}
```

### Error Messages

Provide clear, actionable error messages:

```typescript
// ✅ Good - Specific and helpful
throw new BadRequestException(
  `Invalid year. Must be between 1900 and ${new Date().getFullYear() + 1}`
);

// ❌ Bad - Vague
throw new BadRequestException('Invalid input');
```

### Try-Catch Usage

Use try-catch for external operations:

```typescript
// ✅ Good - Handle external service failures
async uploadEvidence(file: Express.Multer.File) {
  try {
    const result = await this.s3Service.upload(file);
    return result;
  } catch (error) {
    this.logger.error('S3 upload failed', error);
    throw new InternalServerErrorException('Failed to upload file');
  }
}
```

## Comments and Documentation

### JSDoc for Public APIs

```typescript
/**
 * Creates a new vehicle record in the system.
 *
 * @param dto - Vehicle creation data
 * @param officerId - ID of the officer creating the record
 * @returns The created vehicle record
 * @throws {ConflictException} If registration number already exists
 * @throws {BadRequestException} If validation fails
 */
async create(dto: CreateVehicleDto, officerId: string): Promise<Vehicle> {
  // Implementation
}
```

### Inline Comments

Use sparingly and only for complex logic:

```typescript
// ✅ Good - Explains non-obvious logic
// Generate case number format: {StationCode}-{Year}-{SequentialNumber}
// Example: HQ-2025-000001
const caseNumber = await this.generateCaseNumber(stationId);

// ❌ Bad - States the obvious
// Create a vehicle
const vehicle = await this.vehiclesRepository.create(dto);
```

### TODO Comments

```typescript
// TODO: Add pagination to this query
const vehicles = await this.findAll();

// FIXME: This validation is too strict
if (year < 2000) {
  throw new BadRequestException('Year must be >= 2000');
}

// NOTE: This field is deprecated, will be removed in v2.0
const legacyField = data.oldField;
```

## Async/Await

Always use async/await over promises:

```typescript
// ✅ Good
async createVehicle(dto: CreateVehicleDto) {
  const existing = await this.vehiclesRepository.findByRegistration(dto.registrationNumber);
  if (existing) {
    throw new ConflictException('Registration number exists');
  }
  return await this.vehiclesRepository.create(dto);
}

// ❌ Bad
createVehicle(dto: CreateVehicleDto) {
  return this.vehiclesRepository.findByRegistration(dto.registrationNumber)
    .then((existing) => {
      if (existing) {
        throw new ConflictException('Registration number exists');
      }
      return this.vehiclesRepository.create(dto);
    });
}
```

## Prisma Conventions

### Query Organization

```typescript
// ✅ Good - Separate concerns
async findById(id: string) {
  return this.prisma.vehicle.findUnique({
    where: { id },
    include: {
      owner: {
        select: {
          id: true,
          firstName: true,
          lastName: true,
        },
      },
    },
  });
}

// ✅ Good - Reusable select
private readonly vehicleSelect = {
  id: true,
  registrationNumber: true,
  make: true,
  model: true,
  year: true,
  status: true,
  owner: {
    select: {
      id: true,
      firstName: true,
      lastName: true,
    },
  },
};

async findById(id: string) {
  return this.prisma.vehicle.findUnique({
    where: { id },
    select: this.vehicleSelect,
  });
}
```

### Building Where Clauses

```typescript
// ✅ Good - Type-safe builder
private buildWhere(filters: VehicleFiltersDto): Prisma.VehicleWhereInput {
  const where: Prisma.VehicleWhereInput = {};

  if (filters.status) {
    where.status = filters.status;
  }

  if (filters.search) {
    where.OR = [
      { registrationNumber: { contains: filters.search, mode: 'insensitive' } },
      { make: { contains: filters.search, mode: 'insensitive' } },
      { model: { contains: filters.search, mode: 'insensitive' } },
    ];
  }

  return where;
}
```

## Testing Conventions

### Test Structure

```typescript
describe('VehiclesService', () => {
  // Setup
  let service: VehiclesService;
  let repository: VehiclesRepository;

  beforeEach(async () => {
    // Initialize test module
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  // Group related tests
  describe('findById', () => {
    it('should return vehicle if found', async () => {
      // Arrange
      const vehicle = { id: '123', registrationNumber: 'ABC-123' };
      mockRepository.findById.mockResolvedValue(vehicle);

      // Act
      const result = await service.findById('123', 'officer-id');

      // Assert
      expect(result).toEqual(vehicle);
    });

    it('should throw NotFoundException if vehicle not found', async () => {
      // Arrange
      mockRepository.findById.mockResolvedValue(null);

      // Act & Assert
      await expect(service.findById('999', 'officer-id')).rejects.toThrow(
        NotFoundException,
      );
    });
  });
});
```

### Test Naming

```typescript
// ✅ Good - Descriptive
it('should return vehicle if found', async () => {});
it('should throw NotFoundException if vehicle not found', async () => {});
it('should create audit log after successful creation', async () => {});

// ❌ Bad - Vague
it('works', async () => {});
it('test findById', async () => {});
```

## Git Commit Messages

### Commit Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Examples

```bash
# Feature
git commit -m "feat(vehicles): add vehicle creation endpoint"

# Bug fix
git commit -m "fix(cases): resolve case number generation race condition"

# Documentation
git commit -m "docs(api): update vehicle API documentation"

# Refactor
git commit -m "refactor(auth): extract JWT validation to separate service"

# With body
git commit -m "feat(vehicles): add vehicle search by registration

Implements fuzzy search on registration numbers to help officers
find vehicles even with partial or slightly incorrect input.

Closes #123"
```

## Common Patterns

### Dependency Injection

```typescript
// ✅ Good - Constructor injection
@Injectable()
export class VehiclesService {
  constructor(
    private readonly vehiclesRepository: VehiclesRepository,
    private readonly auditService: AuditService,
  ) {}
}

// ❌ Bad - Manual instantiation
@Injectable()
export class VehiclesService {
  private vehiclesRepository = new VehiclesRepository();
}
```

### Repository Pattern

```typescript
// ✅ Good - Repository handles all database operations
async create(dto: CreateVehicleDto) {
  return this.vehiclesRepository.create(dto);
}

// ❌ Bad - Service directly uses Prisma
async create(dto: CreateVehicleDto) {
  return this.prisma.vehicle.create({ data: dto });
}
```

### Validation

```typescript
// ✅ Good - Use DTOs with class-validator
export class CreateVehicleDto {
  @IsString()
  @MinLength(3)
  @MaxLength(20)
  registrationNumber: string;

  @IsString()
  @MaxLength(50)
  make: string;

  @IsOptional()
  @IsInt()
  @Min(1900)
  @Max(2026)
  year?: number;
}
```

## VS Code Settings

Recommended `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[prisma]": {
    "editor.defaultFormatter": "Prisma.prisma"
  }
}
```

## Checklist

Before committing code, verify:

- [ ] No ESLint errors: `npm run lint`
- [ ] Code is formatted: `npm run format`
- [ ] Tests pass: `npm test`
- [ ] Build succeeds: `npm run build`
- [ ] Type checking passes (TypeScript)
- [ ] No console.log statements (use Logger)
- [ ] Error handling is present
- [ ] Audit logging is implemented
- [ ] Documentation is updated

## Next Steps

- **[Contributing](./contributing.md)** - Submit your code
- **[Testing](./testing.md)** - Write quality tests
- **[Troubleshooting](/05-guides/troubleshooting/common-errors.md)** - Fix linting issues
