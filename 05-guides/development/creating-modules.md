# Creating modules

How to create new NestJS modules in OpenJustice, following established patterns.

## Overview

A NestJS module encapsulates a specific feature or domain entity. The OpenJustice follows a consistent pattern for all modules:

```
Module → Controller → Service → Repository → Database
```

## Module Structure

Every module should follow this structure:

```
modules/feature/
├── feature.module.ts           # Module definition & DI configuration
├── feature.controller.ts       # HTTP endpoints (API layer)
├── feature.service.ts          # Business logic
├── feature.repository.ts       # Database operations
├── dto/                        # Data transfer objects
│   ├── create-feature.dto.ts   # Create operation input
│   ├── update-feature.dto.ts   # Update operation input
│   ├── feature-filters.dto.ts  # Query filters
│   └── feature-response.dto.ts # API response format
└── feature.service.spec.ts     # Unit tests (optional)
```

## Step-by-Step Guide

Let's create a new "Vehicles" module as an example.

### Step 1: Create Module Directory

```bash
cd openjustice-server/src/modules
mkdir vehicles
cd vehicles
mkdir dto
```

### Step 2: Define DTOs

DTOs validate input and define output formats.

#### `dto/create-vehicle.dto.ts`

```typescript
import {
  IsString,
  IsOptional,
  IsEnum,
  MinLength,
  MaxLength,
} from 'class-validator';
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';

export class CreateVehicleDto {
  @ApiProperty({
    description: 'Vehicle registration number',
    example: 'ABC-123-XYZ',
  })
  @IsString()
  @MinLength(3)
  @MaxLength(20)
  registrationNumber: string;

  @ApiProperty({
    description: 'Vehicle make',
    example: 'Toyota',
  })
  @IsString()
  @MaxLength(50)
  make: string;

  @ApiProperty({
    description: 'Vehicle model',
    example: 'Corolla',
  })
  @IsString()
  @MaxLength(50)
  model: string;

  @ApiPropertyOptional({
    description: 'Vehicle year',
    example: 2020,
  })
  @IsOptional()
  year?: number;

  @ApiPropertyOptional({
    description: 'Vehicle color',
    example: 'Blue',
  })
  @IsOptional()
  @IsString()
  @MaxLength(30)
  color?: string;

  @ApiProperty({
    description: 'Vehicle status',
    enum: ['active', 'stolen', 'recovered', 'impounded'],
    example: 'active',
  })
  @IsEnum(['active', 'stolen', 'recovered', 'impounded'])
  status: string;
}
```

#### `dto/update-vehicle.dto.ts`

```typescript
import { PartialType } from '@nestjs/swagger';
import { CreateVehicleDto } from './create-vehicle.dto';

export class UpdateVehicleDto extends PartialType(CreateVehicleDto) {
  // All fields from CreateVehicleDto become optional
}
```

#### `dto/vehicle-filters.dto.ts`

```typescript
import { IsOptional, IsString, IsEnum } from 'class-validator';
import { ApiPropertyOptional } from '@nestjs/swagger';

export class VehicleFiltersDto {
  @ApiPropertyOptional({
    description: 'Filter by status',
    enum: ['active', 'stolen', 'recovered', 'impounded'],
  })
  @IsOptional()
  @IsEnum(['active', 'stolen', 'recovered', 'impounded'])
  status?: string;

  @ApiPropertyOptional({
    description: 'Search by registration number, make, or model',
    example: 'Toyota',
  })
  @IsOptional()
  @IsString()
  search?: string;
}
```

### Step 3: Create Repository

The repository handles all database operations using Prisma.

#### `vehicles.repository.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../../common/database/prisma.service';
import { VehicleFiltersDto } from './dto/vehicle-filters.dto';

@Injectable()
export class VehiclesRepository {
  constructor(private readonly prisma: PrismaService) {}

  async findAll(
    filters: VehicleFiltersDto,
    skip: number,
    take: number,
    sortBy = 'createdAt',
    sortOrder: 'asc' | 'desc' = 'desc',
  ) {
    const where = this.buildWhere(filters);

    return this.prisma.vehicle.findMany({
      where,
      skip,
      take,
      orderBy: { [sortBy]: sortOrder },
      include: {
        // Include related data if needed
        owner: {
          select: {
            id: true,
            firstName: true,
            lastName: true,
            nationalId: true,
          },
        },
      },
    });
  }

  async findById(id: string) {
    return this.prisma.vehicle.findUnique({
      where: { id },
      include: {
        owner: {
          select: {
            id: true,
            firstName: true,
            lastName: true,
            nationalId: true,
          },
        },
      },
    });
  }

  async findByRegistrationNumber(registrationNumber: string) {
    return this.prisma.vehicle.findUnique({
      where: { registrationNumber },
      include: {
        owner: true,
      },
    });
  }

  async create(data: {
    registrationNumber: string;
    make: string;
    model: string;
    year?: number;
    color?: string;
    status: string;
    ownerId?: string;
  }) {
    return this.prisma.vehicle.create({
      data,
      include: {
        owner: true,
      },
    });
  }

  async update(
    id: string,
    data: Partial<{
      registrationNumber: string;
      make: string;
      model: string;
      year: number;
      color: string;
      status: string;
      ownerId: string;
    }>,
  ) {
    return this.prisma.vehicle.update({
      where: { id },
      data,
      include: {
        owner: true,
      },
    });
  }

  async delete(id: string) {
    return this.prisma.vehicle.delete({
      where: { id },
    });
  }

  async count(filters: VehicleFiltersDto) {
    const where = this.buildWhere(filters);
    return this.prisma.vehicle.count({ where });
  }

  private buildWhere(filters: VehicleFiltersDto) {
    const where: any = {};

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
}
```

### Step 4: Create Service

The service contains all business logic and validation.

#### `vehicles.service.ts`

```typescript
import {
  Injectable,
  NotFoundException,
  BadRequestException,
  ConflictException,
  Logger,
} from '@nestjs/common';
import { PrismaService } from '../../common/database/prisma.service';
import { VehiclesRepository } from './vehicles.repository';
import { CreateVehicleDto } from './dto/create-vehicle.dto';
import { UpdateVehicleDto } from './dto/update-vehicle.dto';
import { VehicleFiltersDto } from './dto/vehicle-filters.dto';
import {
  PaginationQueryDto,
  PaginatedResponseDto,
} from '../../common/dto/pagination.dto';

@Injectable()
export class VehiclesService {
  private readonly logger = new Logger(VehiclesService.name);

  constructor(
    private readonly vehiclesRepository: VehiclesRepository,
    private readonly prisma: PrismaService,
  ) {}

  async findAll(filters: VehicleFiltersDto, pagination: PaginationQueryDto) {
    const [data, total] = await Promise.all([
      this.vehiclesRepository.findAll(
        filters,
        pagination.skip,
        pagination.take,
        pagination.sortBy || 'createdAt',
        pagination.sortOrder || 'desc',
      ),
      this.vehiclesRepository.count(filters),
    ]);

    return new PaginatedResponseDto(
      data,
      total,
      pagination.page || 1,
      pagination.limit || 20,
    );
  }

  async findById(id: string, officerId: string) {
    const vehicle = await this.vehiclesRepository.findById(id);

    if (!vehicle) {
      throw new NotFoundException(`Vehicle not found: ${id}`);
    }

    // Audit log
    await this.logAudit(officerId, 'read', id, {
      registrationNumber: vehicle.registrationNumber,
    });

    return vehicle;
  }

  async findByRegistrationNumber(registrationNumber: string, officerId: string) {
    const vehicle = await this.vehiclesRepository.findByRegistrationNumber(
      registrationNumber,
    );

    if (!vehicle) {
      throw new NotFoundException(
        `Vehicle not found: ${registrationNumber}`,
      );
    }

    // Audit log
    await this.logAudit(officerId, 'read', vehicle.id, {
      registrationNumber: vehicle.registrationNumber,
    });

    return vehicle;
  }

  async create(dto: CreateVehicleDto, officerId: string) {
    // Check for duplicate registration number
    const existing = await this.vehiclesRepository.findByRegistrationNumber(
      dto.registrationNumber,
    );

    if (existing) {
      throw new ConflictException(
        `Vehicle with registration number ${dto.registrationNumber} already exists`,
      );
    }

    // Validate year if provided
    if (dto.year) {
      const currentYear = new Date().getFullYear();
      if (dto.year < 1900 || dto.year > currentYear + 1) {
        throw new BadRequestException(
          `Invalid year. Must be between 1900 and ${currentYear + 1}`,
        );
      }
    }

    const vehicle = await this.vehiclesRepository.create(dto);

    // Audit log
    await this.logAudit(officerId, 'create', vehicle.id, {
      registrationNumber: vehicle.registrationNumber,
      make: dto.make,
      model: dto.model,
    });

    return vehicle;
  }

  async update(id: string, dto: UpdateVehicleDto, officerId: string) {
    const existing = await this.vehiclesRepository.findById(id);

    if (!existing) {
      throw new NotFoundException(`Vehicle not found: ${id}`);
    }

    // Check for duplicate registration number if changing
    if (dto.registrationNumber && dto.registrationNumber !== existing.registrationNumber) {
      const duplicate = await this.vehiclesRepository.findByRegistrationNumber(
        dto.registrationNumber,
      );

      if (duplicate) {
        throw new ConflictException(
          `Vehicle with registration number ${dto.registrationNumber} already exists`,
        );
      }
    }

    // Validate year if provided
    if (dto.year) {
      const currentYear = new Date().getFullYear();
      if (dto.year < 1900 || dto.year > currentYear + 1) {
        throw new BadRequestException(
          `Invalid year. Must be between 1900 and ${currentYear + 1}`,
        );
      }
    }

    const updated = await this.vehiclesRepository.update(id, dto);

    // Audit log
    await this.logAudit(officerId, 'update', id, {
      registrationNumber: existing.registrationNumber,
      changes: Object.keys(dto),
    });

    return updated;
  }

  async updateStatus(id: string, status: string, officerId: string) {
    const existing = await this.vehiclesRepository.findById(id);

    if (!existing) {
      throw new NotFoundException(`Vehicle not found: ${id}`);
    }

    const validStatuses = ['active', 'stolen', 'recovered', 'impounded'];
    if (!validStatuses.includes(status)) {
      throw new BadRequestException(
        `Invalid status. Must be one of: ${validStatuses.join(', ')}`,
      );
    }

    const updated = await this.vehiclesRepository.update(id, { status });

    // Audit log
    await this.logAudit(officerId, 'status_change', id, {
      registrationNumber: existing.registrationNumber,
      fromStatus: existing.status,
      toStatus: status,
    });

    return updated;
  }

  async delete(id: string, officerId: string) {
    const existing = await this.vehiclesRepository.findById(id);

    if (!existing) {
      throw new NotFoundException(`Vehicle not found: ${id}`);
    }

    await this.vehiclesRepository.delete(id);

    // Audit log
    await this.logAudit(officerId, 'delete', id, {
      registrationNumber: existing.registrationNumber,
    });

    return { message: 'Vehicle deleted successfully' };
  }

  private async logAudit(
    officerId: string,
    action: string,
    entityId: string,
    details: Record<string, any>,
  ) {
    try {
      await this.prisma.auditLog.create({
        data: {
          entityType: 'vehicle',
          entityId,
          officerId,
          action,
          success: true,
          details,
        },
      });
    } catch (err) {
      this.logger.error('Audit log write failed', err);
    }
  }
}
```

### Step 5: Create Controller

The controller defines HTTP endpoints and delegates to the service.

#### `vehicles.controller.ts`

```typescript
import {
  Controller,
  Get,
  Post,
  Patch,
  Delete,
  Body,
  Param,
  Query,
  UseGuards,
} from '@nestjs/common';
import {
  ApiTags,
  ApiOperation,
  ApiResponse,
  ApiBearerAuth,
} from '@nestjs/swagger';
import { VehiclesService } from './vehicles.service';
import { CreateVehicleDto } from './dto/create-vehicle.dto';
import { UpdateVehicleDto } from './dto/update-vehicle.dto';
import { VehicleFiltersDto } from './dto/vehicle-filters.dto';
import { PaginationQueryDto } from '../../common/dto/pagination.dto';
import { JwtAuthGuard } from '../../common/guards/jwt-auth.guard';
import { RolesGuard } from '../../common/guards/roles.guard';
import { Roles } from '../../common/decorators/roles.decorator';
import { CurrentOfficer } from '../../common/decorators/current-officer.decorator';
import type { Officer } from '@prisma/client';

@ApiTags('Vehicles')
@ApiBearerAuth()
@Controller('vehicles')
@UseGuards(JwtAuthGuard, RolesGuard)
export class VehiclesController {
  constructor(private readonly vehiclesService: VehiclesService) {}

  @Get()
  @Roles('Officer', 'Admin', 'Viewer')
  @ApiOperation({ summary: 'Get all vehicles' })
  @ApiResponse({ status: 200, description: 'Returns paginated vehicle list' })
  async findAll(
    @Query() filters: VehicleFiltersDto,
    @Query() pagination: PaginationQueryDto,
  ) {
    return this.vehiclesService.findAll(filters, pagination);
  }

  @Get(':id')
  @Roles('Officer', 'Admin', 'Viewer')
  @ApiOperation({ summary: 'Get vehicle by ID' })
  @ApiResponse({ status: 200, description: 'Returns vehicle details' })
  @ApiResponse({ status: 404, description: 'Vehicle not found' })
  async findById(
    @Param('id') id: string,
    @CurrentOfficer() officer: Officer,
  ) {
    return this.vehiclesService.findById(id, officer.id);
  }

  @Get('registration/:registrationNumber')
  @Roles('Officer', 'Admin', 'Viewer')
  @ApiOperation({ summary: 'Get vehicle by registration number' })
  @ApiResponse({ status: 200, description: 'Returns vehicle details' })
  @ApiResponse({ status: 404, description: 'Vehicle not found' })
  async findByRegistrationNumber(
    @Param('registrationNumber') registrationNumber: string,
    @CurrentOfficer() officer: Officer,
  ) {
    return this.vehiclesService.findByRegistrationNumber(
      registrationNumber,
      officer.id,
    );
  }

  @Post()
  @Roles('Officer', 'Admin')
  @ApiOperation({ summary: 'Create new vehicle record' })
  @ApiResponse({ status: 201, description: 'Vehicle created successfully' })
  @ApiResponse({ status: 400, description: 'Validation error' })
  @ApiResponse({ status: 409, description: 'Registration number already exists' })
  async create(
    @Body() dto: CreateVehicleDto,
    @CurrentOfficer() officer: Officer,
  ) {
    return this.vehiclesService.create(dto, officer.id);
  }

  @Patch(':id')
  @Roles('Officer', 'Admin')
  @ApiOperation({ summary: 'Update vehicle record' })
  @ApiResponse({ status: 200, description: 'Vehicle updated successfully' })
  @ApiResponse({ status: 404, description: 'Vehicle not found' })
  async update(
    @Param('id') id: string,
    @Body() dto: UpdateVehicleDto,
    @CurrentOfficer() officer: Officer,
  ) {
    return this.vehiclesService.update(id, dto, officer.id);
  }

  @Patch(':id/status')
  @Roles('Officer', 'Admin')
  @ApiOperation({ summary: 'Update vehicle status' })
  @ApiResponse({ status: 200, description: 'Status updated successfully' })
  @ApiResponse({ status: 404, description: 'Vehicle not found' })
  async updateStatus(
    @Param('id') id: string,
    @Body('status') status: string,
    @CurrentOfficer() officer: Officer,
  ) {
    return this.vehiclesService.updateStatus(id, status, officer.id);
  }

  @Delete(':id')
  @Roles('Admin')
  @ApiOperation({ summary: 'Delete vehicle record' })
  @ApiResponse({ status: 200, description: 'Vehicle deleted successfully' })
  @ApiResponse({ status: 404, description: 'Vehicle not found' })
  async delete(
    @Param('id') id: string,
    @CurrentOfficer() officer: Officer,
  ) {
    return this.vehiclesService.delete(id, officer.id);
  }
}
```

### Step 6: Create Module

The module registers all components and defines dependencies.

#### `vehicles.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { VehiclesController } from './vehicles.controller';
import { VehiclesService } from './vehicles.service';
import { VehiclesRepository } from './vehicles.repository';

@Module({
  controllers: [VehiclesController],
  providers: [VehiclesService, VehiclesRepository],
  exports: [VehiclesService], // Export if other modules need to use it
})
export class VehiclesModule {}
```

### Step 7: Register in AppModule

Add the new module to `src/app.module.ts`:

```typescript
import { VehiclesModule } from './modules/vehicles/vehicles.module';

@Module({
  imports: [
    // ... other modules
    VehiclesModule,
  ],
})
export class AppModule {}
```

### Step 8: Add Database Model (if needed)

If you need a new database table, add it to `prisma/schema.prisma`:

```prisma
model Vehicle {
  id                 String   @id @default(uuid())
  registrationNumber String   @unique
  make               String
  model              String
  year               Int?
  color              String?
  status             String   @default("active") // active, stolen, recovered, impounded
  ownerId            String?
  owner              Person?  @relation(fields: [ownerId], references: [id])
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt

  @@index([registrationNumber])
  @@index([status])
  @@index([ownerId])
  @@map("vehicles")
}
```

Then create a migration:

```bash
npx prisma migrate dev --name add_vehicles_table
```

### Step 9: Write Tests

Create `vehicles.service.spec.ts`:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { VehiclesService } from './vehicles.service';
import { VehiclesRepository } from './vehicles.repository';
import { PrismaService } from '../../common/database/prisma.service';
import { NotFoundException, ConflictException } from '@nestjs/common';

describe('VehiclesService', () => {
  let service: VehiclesService;
  let repository: VehiclesRepository;

  const mockRepository = {
    findById: jest.fn(),
    findByRegistrationNumber: jest.fn(),
    create: jest.fn(),
    update: jest.fn(),
  };

  const mockPrisma = {
    auditLog: {
      create: jest.fn(),
    },
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        VehiclesService,
        {
          provide: VehiclesRepository,
          useValue: mockRepository,
        },
        {
          provide: PrismaService,
          useValue: mockPrisma,
        },
      ],
    }).compile();

    service = module.get<VehiclesService>(VehiclesService);
    repository = module.get<VehiclesRepository>(VehiclesRepository);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('findById', () => {
    it('should return vehicle if found', async () => {
      const vehicle = {
        id: '123',
        registrationNumber: 'ABC-123',
        make: 'Toyota',
        model: 'Corolla',
        status: 'active',
      };

      mockRepository.findById.mockResolvedValue(vehicle);

      const result = await service.findById('123', 'officer-id');

      expect(result).toEqual(vehicle);
      expect(mockRepository.findById).toHaveBeenCalledWith('123');
    });

    it('should throw NotFoundException if vehicle not found', async () => {
      mockRepository.findById.mockResolvedValue(null);

      await expect(service.findById('999', 'officer-id')).rejects.toThrow(
        NotFoundException,
      );
    });
  });

  describe('create', () => {
    it('should create vehicle successfully', async () => {
      const dto = {
        registrationNumber: 'ABC-123',
        make: 'Toyota',
        model: 'Corolla',
        status: 'active',
      };

      const created = { id: '123', ...dto };

      mockRepository.findByRegistrationNumber.mockResolvedValue(null);
      mockRepository.create.mockResolvedValue(created);

      const result = await service.create(dto, 'officer-id');

      expect(result).toEqual(created);
      expect(mockRepository.create).toHaveBeenCalledWith(dto);
    });

    it('should throw ConflictException if registration number exists', async () => {
      const dto = {
        registrationNumber: 'ABC-123',
        make: 'Toyota',
        model: 'Corolla',
        status: 'active',
      };

      mockRepository.findByRegistrationNumber.mockResolvedValue({ id: '999' });

      await expect(service.create(dto, 'officer-id')).rejects.toThrow(
        ConflictException,
      );
    });
  });
});
```

## Best Practices

### 1. Validation

Always validate input in DTOs:

```typescript
@IsString()
@MinLength(3)
@MaxLength(20)
registrationNumber: string;
```

### 2. Error Handling

Use appropriate HTTP exceptions:

```typescript
// 404 Not Found
throw new NotFoundException(`Vehicle not found: ${id}`);

// 400 Bad Request
throw new BadRequestException('Invalid year');

// 409 Conflict
throw new ConflictException('Registration number already exists');

// 403 Forbidden
throw new ForbiddenException('Insufficient permissions');
```

### 3. Audit Logging

Always log important operations:

```typescript
await this.logAudit(officerId, 'create', vehicle.id, {
  registrationNumber: vehicle.registrationNumber,
});
```

### 4. Pagination

Always paginate large datasets:

```typescript
async findAll(filters: FilterDto, pagination: PaginationQueryDto) {
  const [data, total] = await Promise.all([
    this.repository.findAll(filters, pagination.skip, pagination.take),
    this.repository.count(filters),
  ]);

  return new PaginatedResponseDto(data, total, pagination.page, pagination.limit);
}
```

### 5. Transaction Management

Use transactions for multi-step operations:

```typescript
async transferOwnership(vehicleId: string, newOwnerId: string) {
  return this.prisma.$transaction(async (tx) => {
    // Update vehicle
    const vehicle = await tx.vehicle.update({
      where: { id: vehicleId },
      data: { ownerId: newOwnerId },
    });

    // Log transfer
    await tx.auditLog.create({
      data: {
        entityType: 'vehicle',
        entityId: vehicleId,
        action: 'transfer_ownership',
        details: { newOwnerId },
      },
    });

    return vehicle;
  });
}
```

### 6. Swagger Documentation

Document all endpoints:

```typescript
@ApiOperation({ summary: 'Create new vehicle record' })
@ApiResponse({ status: 201, description: 'Vehicle created successfully' })
@ApiResponse({ status: 400, description: 'Validation error' })
@ApiResponse({ status: 409, description: 'Registration number already exists' })
async create(@Body() dto: CreateVehicleDto) {
  // ...
}
```

## Testing Your Module

### 1. Start the Server

```bash
npm run start:dev
```

### 2. Test with Postman/Insomnia

**Create Vehicle:**
```http
POST http://localhost:4000/api/v1/vehicles
Authorization: Bearer <your-jwt-token>
Content-Type: application/json

{
  "registrationNumber": "ABC-123-XYZ",
  "make": "Toyota",
  "model": "Corolla",
  "year": 2020,
  "color": "Blue",
  "status": "active"
}
```

**Get All Vehicles:**
```http
GET http://localhost:4000/api/v1/vehicles?page=1&limit=20
Authorization: Bearer <your-jwt-token>
```

**Get Vehicle by ID:**
```http
GET http://localhost:4000/api/v1/vehicles/123
Authorization: Bearer <your-jwt-token>
```

### 3. Run Unit Tests

```bash
npm test vehicles.service.spec.ts
```

### 4. Check API Documentation

Visit: `http://localhost:4000/api/docs`

## Common Pitfalls

### 1. Forgetting to Export Module

If other modules need to use your service, export it:

```typescript
@Module({
  // ...
  exports: [VehiclesService], // ✅ Export
})
```

### 2. Missing Prisma Relations

Include related data in repository queries:

```typescript
return this.prisma.vehicle.findUnique({
  where: { id },
  include: {
    owner: true, // ✅ Include owner data
  },
});
```

### 3. Not Handling Errors

Always wrap audit logs in try-catch:

```typescript
try {
  await this.prisma.auditLog.create({...});
} catch (err) {
  this.logger.error('Audit log write failed', err);
}
```

### 4. Inconsistent Naming

Follow conventions:
- Files: `feature.service.ts` (lowercase, kebab-case)
- Classes: `FeatureService` (PascalCase)
- Methods: `findById()` (camelCase)

## Next Steps

- **[Database Migrations](./database-migrations.md)** - Learn Prisma migration workflow
- **[Testing](./testing.md)** - Write tests
- **[Code Style](./code-style.md)** - Follow style guidelines
- **[API Reference](/04-api-reference/README.md)** - Document your API
