# Service-repository pattern

## Introduction

OpenJustice follows the **Service-Repository pattern**, a clean architecture design that separates business logic from data access. This pattern provides:

- **Testability:** Easy to mock repositories for unit testing services
- **Maintainability:** Clear separation of concerns
- **Reusability:** Services can coordinate multiple repositories
- **Flexibility:** Easy to swap data sources (e.g., PostgreSQL → MongoDB)

## Pattern Overview

```
┌─────────────────────────────────────────────────────────────┐
│                       Controller                             │
│  - HTTP request handling                                     │
│  - Input validation (DTOs)                                   │
│  - Authentication/authorization checks                       │
│  - Response formatting                                       │
└───────────────────────┬─────────────────────────────────────┘
                        │ calls
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                        Service                               │
│  - Business logic and rules                                  │
│  - Transaction coordination                                  │
│  - Multi-repository orchestration                            │
│  - Audit logging                                             │
│  - Event triggering (webhooks)                               │
└───────────────────────┬─────────────────────────────────────┘
                        │ calls
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                      Repository                              │
│  - CRUD operations                                           │
│  - Complex queries                                           │
│  - Data mapping (Prisma ↔ DTOs)                             │
│  - Filtering and pagination                                  │
└───────────────────────┬─────────────────────────────────────┘
                        │ uses
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    Prisma ORM                                │
│  - Type-safe database client                                 │
│  - Query builder                                             │
│  - Migration management                                      │
└───────────────────────┬─────────────────────────────────────┘
                        │ queries
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   PostgreSQL Database                        │
└─────────────────────────────────────────────────────────────┘
```

## Layer Responsibilities

### Controller Layer

**Responsibilities:**
- Accept HTTP requests
- Validate input with DTOs
- Check authentication (JWT)
- Check authorization (RBAC permissions)
- Call service methods
- Format responses
- Handle HTTP errors

**What NOT to do:**
- ❌ NO business logic
- ❌ NO direct database calls
- ❌ NO data transformation logic

**Example:**
```typescript
// cases.controller.ts
@Controller('cases')
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class CasesController {
  constructor(private readonly casesService: CasesService) {}

  @Post()
  @Permissions({ resource: 'cases', action: 'create', scope: 'station' })
  async create(
    @Body() dto: CreateCaseDto,
    @CurrentUser() user: JwtPayload,
  ) {
    // Thin controller - just calls service
    return this.casesService.create(dto, user.id);
  }

  @Get(':id')
  @Permissions({ resource: 'cases', action: 'read', scope: 'station' })
  async findOne(
    @Param('id') id: string,
    @CurrentUser() user: JwtPayload,
  ) {
    return this.casesService.findById(id, user.id);
  }
}
```

### Service Layer

**Responsibilities:**
- Enforce business rules
- Validate data beyond basic type checking
- Coordinate multiple repositories
- Manage transactions
- Log audit trails
- Trigger webhooks/events
- Transform data between repositories and controllers

**What NOT to do:**
- ❌ NO direct Prisma calls (use repositories)
- ❌ NO HTTP concerns (status codes, headers)

**Example:**
```typescript
// cases.service.ts
@Injectable()
export class CasesService {
  constructor(
    private readonly casesRepository: CasesRepository,
    private readonly auditService: AuditService,
  ) {}

  async create(data: CreateCaseDto, officerId: string) {
    // 1. Business rule validation
    const validSeverities = ['minor', 'major', 'critical'];
    if (!validSeverities.includes(data.severity)) {
      throw new BadRequestException(
        `Invalid severity. Must be one of: ${validSeverities.join(', ')}`
      );
    }

    // 2. Create via repository
    const caseRecord = await this.casesRepository.create({
      ...data,
      officerId,
    });

    // 3. Audit logging
    await this.auditService.logAction({
      entityType: 'case',
      entityId: caseRecord.id,
      officerId,
      action: 'create',
      details: { caseNumber: caseRecord.caseNumber },
      success: true,
    });

    // 4. Return result
    return caseRecord;
  }

  async updateStatus(
    id: string,
    newStatus: string,
    officerId: string,
  ) {
    // 1. Fetch current case
    const caseRecord = await this.casesRepository.findById(id);
    if (!caseRecord) {
      throw new NotFoundException(`Case not found: ${id}`);
    }

    // 2. Validate status transition (business rule)
    const validTransitions = {
      open: ['investigating', 'closed'],
      investigating: ['charged', 'closed'],
      charged: ['court', 'closed'],
      court: ['closed'],
      closed: [],
    };

    const allowed = validTransitions[caseRecord.status] || [];
    if (!allowed.includes(newStatus)) {
      throw new BusinessRuleException(
        `Cannot transition from ${caseRecord.status} to ${newStatus}`
      );
    }

    // 3. Update via repository
    const updated = await this.casesRepository.updateStatus(id, newStatus);

    // 4. Audit log
    await this.auditService.logAction({
      entityType: 'case',
      entityId: id,
      officerId,
      action: 'update',
      details: {
        field: 'status',
        oldValue: caseRecord.status,
        newValue: newStatus,
      },
      success: true,
    });

    return updated;
  }
}
```

### Repository Layer

**Responsibilities:**
- Execute database queries via Prisma
- Filter, sort, paginate results
- Map Prisma models to DTOs
- Handle database transactions
- Optimize queries with indexes

**What NOT to do:**
- ❌ NO business logic
- ❌ NO audit logging
- ❌ NO HTTP error handling

**Example:**
```typescript
// cases.repository.ts
export interface CaseFilters {
  status?: string;
  category?: string;
  severity?: string;
  stationId?: string;
  officerId?: string;
  search?: string;
}

@Injectable()
export class CasesRepository {
  constructor(private readonly prisma: PrismaService) {}

  async findAll(
    filters: CaseFilters,
    skip: number,
    take: number,
    sortBy = 'createdAt',
    sortOrder: 'asc' | 'desc' = 'desc',
  ) {
    const where = this.buildWhere(filters);

    return this.prisma.case.findMany({
      where,
      skip,
      take,
      orderBy: { [sortBy]: sortOrder },
      include: {
        station: { select: { id: true, name: true, code: true } },
        officer: { select: { id: true, badge: true, name: true } },
        persons: {
          include: {
            person: {
              select: {
                id: true,
                firstName: true,
                lastName: true,
                nationalId: true,
              },
            },
          },
        },
      },
    });
  }

  async findById(id: string) {
    return this.prisma.case.findUnique({
      where: { id },
      include: {
        station: { select: { id: true, name: true, code: true } },
        officer: { select: { id: true, badge: true, name: true } },
        persons: {
          include: {
            person: {
              select: {
                id: true,
                firstName: true,
                lastName: true,
                nationalId: true,
                gender: true,
                dob: true,
              },
            },
          },
        },
        evidence: {
          include: {
            evidence: {
              select: {
                id: true,
                type: true,
                description: true,
                qrCode: true,
                status: true,
              },
            },
          },
        },
      },
    });
  }

  async create(data: {
    title: string;
    description?: string;
    category: string;
    severity: string;
    incidentDate: Date;
    location?: string;
    latitude?: number;
    longitude?: number;
    ward?: string;
    district?: string;
    stationId: string;
    officerId: string;
  }) {
    // Generate unique case number
    const caseNumber = await this.generateCaseNumber(data.stationId);

    return this.prisma.case.create({
      data: {
        ...data,
        caseNumber,
        status: 'open',
      },
      include: {
        station: true,
        officer: true,
      },
    });
  }

  async updateStatus(id: string, status: string) {
    return this.prisma.case.update({
      where: { id },
      data: { status },
      include: {
        station: true,
        officer: true,
      },
    });
  }

  async count(filters: CaseFilters) {
    const where = this.buildWhere(filters);
    return this.prisma.case.count({ where });
  }

  private buildWhere(filters: CaseFilters) {
    const where: any = {};

    if (filters.status) where.status = filters.status;
    if (filters.category) where.category = filters.category;
    if (filters.severity) where.severity = filters.severity;
    if (filters.stationId) where.stationId = filters.stationId;
    if (filters.officerId) where.officerId = filters.officerId;

    if (filters.search) {
      where.OR = [
        { caseNumber: { contains: filters.search, mode: 'insensitive' } },
        { title: { contains: filters.search, mode: 'insensitive' } },
        { description: { contains: filters.search, mode: 'insensitive' } },
      ];
    }

    return where;
  }

  private async generateCaseNumber(stationId: string): Promise<string> {
    const station = await this.prisma.station.findUnique({
      where: { id: stationId },
      select: { code: true },
    });

    if (!station) {
      throw new Error('Station not found');
    }

    const year = new Date().getFullYear();
    const prefix = `${station.code}-${year}`;

    // Get latest case number for this station/year
    const latestCase = await this.prisma.case.findFirst({
      where: {
        caseNumber: { startsWith: prefix },
      },
      orderBy: { caseNumber: 'desc' },
      select: { caseNumber: true },
    });

    let sequentialNumber = 1;
    if (latestCase) {
      const parts = latestCase.caseNumber.split('-');
      sequentialNumber = parseInt(parts[parts.length - 1], 10) + 1;
    }

    return `${prefix}-${sequentialNumber.toString().padStart(6, '0')}`;
  }
}
```

## Complete Example: Person Management

### 1. DTO Definitions

```typescript
// dto/create-person.dto.ts
import { IsString, IsOptional, IsDateString, IsEnum, IsArray, MinLength } from 'class-validator';

export class CreatePersonDto {
  @IsString()
  @IsOptional()
  nationalId?: string;

  @IsString()
  @MinLength(2)
  firstName: string;

  @IsString()
  @MinLength(2)
  lastName: string;

  @IsString()
  @IsOptional()
  middleName?: string;

  @IsArray()
  @IsOptional()
  aliases?: string[];

  @IsDateString()
  @IsOptional()
  dob?: string;

  @IsEnum(['male', 'female', 'other'])
  @IsOptional()
  gender?: string;

  @IsString()
  @IsOptional()
  address?: string;

  @IsString()
  @IsOptional()
  phone?: string;

  @IsString()
  @IsOptional()
  email?: string;
}

// dto/person-response.dto.ts
export class PersonResponseDto {
  id: string;
  nationalId?: string;
  firstName: string;
  lastName: string;
  middleName?: string;
  fullName: string;
  aliases: string[];
  dob?: Date;
  gender?: string;
  address?: string;  // Decrypted for authorized officers
  phone?: string;    // Decrypted for authorized officers
  email?: string;    // Decrypted for authorized officers
  photoUrl?: string;
  isWanted: boolean;
  riskLevel?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

### 2. Repository Implementation

```typescript
// persons.repository.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../../common/database/prisma.service';
import { encrypt, decrypt } from '../../common/utils/encryption.util';

export interface PersonFilters {
  search?: string;
  nationalId?: string;
  isWanted?: boolean;
  riskLevel?: string;
  createdById?: string;
}

@Injectable()
export class PersonsRepository {
  constructor(private readonly prisma: PrismaService) {}

  async findAll(
    filters: PersonFilters,
    skip: number,
    take: number,
    sortBy = 'createdAt',
    sortOrder: 'asc' | 'desc' = 'desc',
  ) {
    const where = this.buildWhere(filters);

    return this.prisma.person.findMany({
      where,
      skip,
      take,
      orderBy: { [sortBy]: sortOrder },
      include: {
        createdBy: {
          select: { id: true, badge: true, name: true },
        },
        wantedPerson: {
          select: {
            id: true,
            status: true,
            dangerLevel: true,
            warrantNumber: true,
          },
        },
      },
    });
  }

  async findById(id: string) {
    return this.prisma.person.findUnique({
      where: { id },
      include: {
        createdBy: {
          select: { id: true, badge: true, name: true },
        },
        cases: {
          include: {
            case: {
              select: {
                id: true,
                caseNumber: true,
                title: true,
                status: true,
                category: true,
                severity: true,
                incidentDate: true,
              },
            },
          },
        },
        wantedPerson: true,
      },
    });
  }

  async findByNationalId(nationalId: string) {
    return this.prisma.person.findFirst({
      where: { nationalId },
      include: {
        cases: {
          include: {
            case: {
              select: {
                id: true,
                caseNumber: true,
                status: true,
                category: true,
                severity: true,
              },
            },
          },
        },
      },
    });
  }

  async create(data: {
    nationalId?: string;
    firstName: string;
    lastName: string;
    middleName?: string;
    aliases?: string[];
    dob?: Date;
    gender?: string;
    address?: string;
    phone?: string;
    email?: string;
    createdById: string;
  }) {
    // Encrypt PII fields
    const addressEncrypted = data.address ? encrypt(data.address) : undefined;
    const phoneEncrypted = data.phone ? encrypt(data.phone) : undefined;
    const emailEncrypted = data.email ? encrypt(data.email) : undefined;

    const fullName = [data.firstName, data.middleName, data.lastName]
      .filter(Boolean)
      .join(' ');

    return this.prisma.person.create({
      data: {
        nationalId: data.nationalId,
        firstName: data.firstName,
        lastName: data.lastName,
        middleName: data.middleName,
        fullName,
        aliases: data.aliases || [],
        dob: data.dob,
        gender: data.gender,
        addressEncrypted,
        phoneEncrypted,
        emailEncrypted,
        createdById: data.createdById,
      },
      include: {
        createdBy: {
          select: { id: true, badge: true, name: true },
        },
      },
    });
  }

  async update(id: string, data: Partial<typeof create>) {
    const updateData: any = { ...data };

    // Encrypt PII if provided
    if (data.address) updateData.addressEncrypted = encrypt(data.address);
    if (data.phone) updateData.phoneEncrypted = encrypt(data.phone);
    if (data.email) updateData.emailEncrypted = encrypt(data.email);

    // Remove plaintext fields
    delete updateData.address;
    delete updateData.phone;
    delete updateData.email;

    if (data.firstName || data.lastName || data.middleName) {
      const current = await this.prisma.person.findUnique({
        where: { id },
        select: { firstName: true, lastName: true, middleName: true },
      });

      updateData.fullName = [
        data.firstName || current.firstName,
        data.middleName || current.middleName,
        data.lastName || current.lastName,
      ]
        .filter(Boolean)
        .join(' ');
    }

    return this.prisma.person.update({
      where: { id },
      data: updateData,
      include: {
        createdBy: {
          select: { id: true, badge: true, name: true },
        },
      },
    });
  }

  async count(filters: PersonFilters) {
    const where = this.buildWhere(filters);
    return this.prisma.person.count({ where });
  }

  private buildWhere(filters: PersonFilters) {
    const where: any = {};

    if (filters.nationalId) where.nationalId = filters.nationalId;
    if (filters.isWanted !== undefined) where.isWanted = filters.isWanted;
    if (filters.riskLevel) where.riskLevel = filters.riskLevel;
    if (filters.createdById) where.createdById = filters.createdById;

    if (filters.search) {
      where.OR = [
        { nationalId: { contains: filters.search, mode: 'insensitive' } },
        { firstName: { contains: filters.search, mode: 'insensitive' } },
        { lastName: { contains: filters.search, mode: 'insensitive' } },
        { fullName: { contains: filters.search, mode: 'insensitive' } },
      ];
    }

    return where;
  }

  // Helper to decrypt PII
  decryptPerson(person: any) {
    if (person.addressEncrypted) {
      person.address = decrypt(person.addressEncrypted);
    }
    if (person.phoneEncrypted) {
      person.phone = decrypt(person.phoneEncrypted);
    }
    if (person.emailEncrypted) {
      person.email = decrypt(person.emailEncrypted);
    }
    return person;
  }
}
```

### 3. Service Implementation

```typescript
// persons.service.ts
@Injectable()
export class PersonsService {
  constructor(
    private readonly personsRepository: PersonsRepository,
    private readonly auditService: AuditService,
  ) {}

  async findAll(filters: PersonFilters, pagination: PaginationQueryDto) {
    const [data, total] = await Promise.all([
      this.personsRepository.findAll(
        filters,
        pagination.skip,
        pagination.take,
        pagination.sortBy || 'createdAt',
        pagination.sortOrder || 'desc',
      ),
      this.personsRepository.count(filters),
    ]);

    // Decrypt PII for authorized users
    const decrypted = data.map((person) =>
      this.personsRepository.decryptPerson(person),
    );

    return new PaginatedResponseDto(
      decrypted,
      total,
      pagination.page || 1,
      pagination.limit || 20,
    );
  }

  async findById(id: string, officerId: string) {
    const person = await this.personsRepository.findById(id);
    if (!person) {
      throw new NotFoundException(`Person not found: ${id}`);
    }

    // Audit read access
    await this.auditService.logAction({
      entityType: 'person',
      entityId: id,
      officerId,
      action: 'read',
      details: { nationalId: person.nationalId },
      success: true,
    });

    // Decrypt PII
    return this.personsRepository.decryptPerson(person);
  }

  async create(data: CreatePersonDto, officerId: string) {
    // Business rule: Check for duplicate national ID
    if (data.nationalId) {
      const existing = await this.personsRepository.findByNationalId(
        data.nationalId,
      );
      if (existing) {
        throw new BadRequestException(
          `Person with national ID ${data.nationalId} already exists`,
        );
      }
    }

    const person = await this.personsRepository.create({
      ...data,
      createdById: officerId,
    });

    // Audit
    await this.auditService.logAction({
      entityType: 'person',
      entityId: person.id,
      officerId,
      action: 'create',
      details: { nationalId: person.nationalId },
      success: true,
    });

    return this.personsRepository.decryptPerson(person);
  }

  async update(id: string, data: UpdatePersonDto, officerId: string) {
    const existing = await this.personsRepository.findById(id);
    if (!existing) {
      throw new NotFoundException(`Person not found: ${id}`);
    }

    // Business rule: Cannot change national ID if already set
    if (data.nationalId && existing.nationalId && data.nationalId !== existing.nationalId) {
      throw new BusinessRuleException('Cannot change national ID');
    }

    const updated = await this.personsRepository.update(id, data);

    // Audit
    await this.auditService.logAction({
      entityType: 'person',
      entityId: id,
      officerId,
      action: 'update',
      details: { changes: data },
      success: true,
    });

    return this.personsRepository.decryptPerson(updated);
  }
}
```

### 4. Controller Implementation

```typescript
// persons.controller.ts
@Controller('persons')
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class PersonsController {
  constructor(private readonly personsService: PersonsService) {}

  @Get()
  @Permissions({ resource: 'persons', action: 'read', scope: 'station' })
  async findAll(
    @Query() filters: PersonFiltersDto,
    @Query() pagination: PaginationQueryDto,
  ) {
    return this.personsService.findAll(filters, pagination);
  }

  @Get(':id')
  @Permissions({ resource: 'persons', action: 'read', scope: 'station' })
  async findOne(@Param('id') id: string, @CurrentUser() user: JwtPayload) {
    return this.personsService.findById(id, user.id);
  }

  @Post()
  @Permissions({ resource: 'persons', action: 'create', scope: 'station' })
  async create(@Body() dto: CreatePersonDto, @CurrentUser() user: JwtPayload) {
    return this.personsService.create(dto, user.id);
  }

  @Patch(':id')
  @Permissions({ resource: 'persons', action: 'update', scope: 'station' })
  async update(
    @Param('id') id: string,
    @Body() dto: UpdatePersonDto,
    @CurrentUser() user: JwtPayload,
  ) {
    return this.personsService.update(id, dto, user.id);
  }
}
```

## Testing Strategy

### Unit Testing Services

```typescript
describe('PersonsService', () => {
  let service: PersonsService;
  let repository: jest.Mocked<PersonsRepository>;
  let auditService: jest.Mocked<AuditService>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        PersonsService,
        {
          provide: PersonsRepository,
          useValue: {
            findAll: jest.fn(),
            findById: jest.fn(),
            create: jest.fn(),
            decryptPerson: jest.fn((p) => p),
          },
        },
        {
          provide: AuditService,
          useValue: { logAction: jest.fn() },
        },
      ],
    }).compile();

    service = module.get<PersonsService>(PersonsService);
    repository = module.get(PersonsRepository);
    auditService = module.get(AuditService);
  });

  it('should create a person', async () => {
    const dto = {
      firstName: 'John',
      lastName: 'Doe',
      nationalId: '1234567890',
    };

    const created = { id: '123', ...dto };
    repository.create.mockResolvedValue(created);

    const result = await service.create(dto, 'officer-id');

    expect(result.id).toBe('123');
    expect(repository.create).toHaveBeenCalledWith({
      ...dto,
      createdById: 'officer-id',
    });
    expect(auditService.logAction).toHaveBeenCalledWith(
      expect.objectContaining({ action: 'create' }),
    );
  });

  it('should throw error for duplicate national ID', async () => {
    const dto = { firstName: 'John', lastName: 'Doe', nationalId: '1234567890' };
    repository.findByNationalId.mockResolvedValue({ id: 'existing' } as any);

    await expect(service.create(dto, 'officer-id')).rejects.toThrow(
      BadRequestException,
    );
  });
});
```

## Benefits of This Pattern

1. **Separation of Concerns:** Each layer has a clear responsibility
2. **Testability:** Easy to mock repositories and test services in isolation
3. **Maintainability:** Changes to data access don't affect business logic
4. **Reusability:** Services can coordinate multiple repositories
5. **Flexibility:** Easy to swap data sources
6. **Type Safety:** TypeScript provides compile-time safety throughout

## Best Practices

1. **Keep Controllers Thin:** Only HTTP concerns, delegate to services
2. **Services Own Business Logic:** All validation and rules in services
3. **Repositories Are Dumb:** Just data access, no logic
4. **Always Audit:** Log all state-changing operations
5. **Use Transactions:** Coordinate multi-repository operations
6. **DTOs for Validation:** Use class-validator for input validation
7. **Type Everything:** Leverage TypeScript for safety

## Next Steps

- [Authentication Flow](./authentication-flow.md)
- [RBAC Permissions](./rbac-permissions.md)
- [Backend Development Guide](../06-development/backend-development.md)
