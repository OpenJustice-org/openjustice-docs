# Testing guide

Testing strategies, tools, and best practices for OpenJustice.

## Overview

OpenJustice uses a layered testing approach:

- **Unit Tests:** Test individual functions and methods in isolation
- **Integration Tests:** Test module interactions and database operations
- **E2E Tests:** Test complete user flows through the API
- **Test Framework:** Jest for unit/integration, Playwright for E2E

## Testing Stack

| Type | Tool | Purpose |
|------|------|---------|
| Unit & Integration | Jest 30 | Test runner and assertion library |
| Mocking | Jest mocks | Mock dependencies |
| E2E | Playwright (planned) | Browser-based end-to-end tests |
| Coverage | Jest coverage | Code coverage reporting |
| HTTP Testing | Supertest | Test API endpoints |

## Project Configuration

### Jest Configuration

**package.json:**

```json
{
  "jest": {
    "moduleFileExtensions": ["js", "json", "ts"],
    "rootDir": "src",
    "testRegex": ".*\\.spec\\.ts$",
    "transform": {
      "^.+\\.(t|j)s$": "ts-jest"
    },
    "collectCoverageFrom": ["**/*.(t|j)s"],
    "coverageDirectory": "../coverage",
    "testEnvironment": "node"
  }
}
```

### Test Scripts

```bash
# Run all tests
npm test

# Watch mode (re-run on file changes)
npm run test:watch

# Generate coverage report
npm run test:cov

# Debug tests
npm run test:debug

# E2E tests
npm run test:e2e
```

## Unit Testing

### Basic Service Test

Unit tests verify individual service methods in isolation by mocking dependencies.

**Example: `vehicles.service.spec.ts`**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { VehiclesService } from './vehicles.service';
import { VehiclesRepository } from './vehicles.repository';
import { PrismaService } from '../../common/database/prisma.service';
import { NotFoundException, ConflictException } from '@nestjs/common';

describe('VehiclesService', () => {
  let service: VehiclesService;
  let repository: VehiclesRepository;
  let prisma: PrismaService;

  // Mock repository
  const mockRepository = {
    findById: jest.fn(),
    findByRegistrationNumber: jest.fn(),
    findAll: jest.fn(),
    count: jest.fn(),
    create: jest.fn(),
    update: jest.fn(),
    delete: jest.fn(),
  };

  // Mock Prisma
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
    prisma = module.get<PrismaService>(PrismaService);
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
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      mockRepository.findById.mockResolvedValue(vehicle);

      const result = await service.findById('123', 'officer-id');

      expect(result).toEqual(vehicle);
      expect(mockRepository.findById).toHaveBeenCalledWith('123');
      expect(mockPrisma.auditLog.create).toHaveBeenCalled();
    });

    it('should throw NotFoundException if vehicle not found', async () => {
      mockRepository.findById.mockResolvedValue(null);

      await expect(service.findById('999', 'officer-id')).rejects.toThrow(
        NotFoundException,
      );
      expect(mockRepository.findById).toHaveBeenCalledWith('999');
    });
  });

  describe('create', () => {
    const dto = {
      registrationNumber: 'ABC-123',
      make: 'Toyota',
      model: 'Corolla',
      year: 2020,
      color: 'Blue',
      status: 'active',
    };

    it('should create vehicle successfully', async () => {
      const created = { id: '123', ...dto, createdAt: new Date(), updatedAt: new Date() };

      mockRepository.findByRegistrationNumber.mockResolvedValue(null);
      mockRepository.create.mockResolvedValue(created);

      const result = await service.create(dto, 'officer-id');

      expect(result).toEqual(created);
      expect(mockRepository.findByRegistrationNumber).toHaveBeenCalledWith(dto.registrationNumber);
      expect(mockRepository.create).toHaveBeenCalledWith(dto);
      expect(mockPrisma.auditLog.create).toHaveBeenCalled();
    });

    it('should throw ConflictException if registration number exists', async () => {
      mockRepository.findByRegistrationNumber.mockResolvedValue({ id: '999' });

      await expect(service.create(dto, 'officer-id')).rejects.toThrow(
        ConflictException,
      );
      expect(mockRepository.create).not.toHaveBeenCalled();
    });

    it('should throw BadRequestException for invalid year', async () => {
      const invalidDto = { ...dto, year: 1800 };

      mockRepository.findByRegistrationNumber.mockResolvedValue(null);

      await expect(service.create(invalidDto, 'officer-id')).rejects.toThrow(
        'Invalid year',
      );
    });
  });

  describe('update', () => {
    it('should update vehicle successfully', async () => {
      const existing = {
        id: '123',
        registrationNumber: 'ABC-123',
        make: 'Toyota',
        model: 'Corolla',
        status: 'active',
      };

      const updates = { color: 'Red' };
      const updated = { ...existing, ...updates };

      mockRepository.findById.mockResolvedValue(existing);
      mockRepository.update.mockResolvedValue(updated);

      const result = await service.update('123', updates, 'officer-id');

      expect(result).toEqual(updated);
      expect(mockRepository.update).toHaveBeenCalledWith('123', updates);
    });

    it('should throw NotFoundException if vehicle not found', async () => {
      mockRepository.findById.mockResolvedValue(null);

      await expect(service.update('999', {}, 'officer-id')).rejects.toThrow(
        NotFoundException,
      );
    });
  });

  describe('delete', () => {
    it('should delete vehicle successfully', async () => {
      const vehicle = {
        id: '123',
        registrationNumber: 'ABC-123',
        status: 'active',
      };

      mockRepository.findById.mockResolvedValue(vehicle);
      mockRepository.delete.mockResolvedValue(vehicle);

      const result = await service.delete('123', 'officer-id');

      expect(result).toEqual({ message: 'Vehicle deleted successfully' });
      expect(mockRepository.delete).toHaveBeenCalledWith('123');
    });
  });
});
```

### Testing Best Practices

#### 1. Arrange-Act-Assert Pattern

```typescript
it('should create case successfully', async () => {
  // Arrange - Set up test data and mocks
  const dto = { title: 'Test Case', category: 'theft' };
  mockRepository.create.mockResolvedValue({ id: '123', ...dto });

  // Act - Execute the method
  const result = await service.create(dto, 'officer-id');

  // Assert - Verify results
  expect(result).toEqual({ id: '123', ...dto });
  expect(mockRepository.create).toHaveBeenCalledWith(dto);
});
```

#### 2. Test Edge Cases

```typescript
describe('findAll with pagination', () => {
  it('should return first page', async () => {
    // Test page 1
  });

  it('should return empty array for page beyond data', async () => {
    // Test pagination edge case
  });

  it('should handle limit of 1', async () => {
    // Test minimum limit
  });

  it('should cap limit at 100', async () => {
    // Test maximum limit
  });
});
```

#### 3. Test Error Conditions

```typescript
describe('error handling', () => {
  it('should throw NotFoundException for invalid ID', async () => {
    mockRepository.findById.mockResolvedValue(null);
    await expect(service.findById('invalid')).rejects.toThrow(NotFoundException);
  });

  it('should handle database errors gracefully', async () => {
    mockRepository.create.mockRejectedValue(new Error('Database error'));
    await expect(service.create(dto)).rejects.toThrow();
  });
});
```

#### 4. Mock External Dependencies

```typescript
// Mock file upload service
const mockUploadService = {
  uploadFile: jest.fn().mockResolvedValue({
    url: 'https://s3.example.com/file.jpg',
    key: 'evidence/file.jpg',
  }),
};

// Mock email service
const mockEmailService = {
  sendEmail: jest.fn().mockResolvedValue(true),
};
```

## Integration Testing

Integration tests verify that modules work together correctly, including database operations.

### Repository Integration Test

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { VehiclesRepository } from './vehicles.repository';
import { PrismaService } from '../../common/database/prisma.service';

describe('VehiclesRepository (Integration)', () => {
  let repository: VehiclesRepository;
  let prisma: PrismaService;

  beforeAll(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [VehiclesRepository, PrismaService],
    }).compile();

    repository = module.get<VehiclesRepository>(VehiclesRepository);
    prisma = module.get<PrismaService>(PrismaService);
  });

  afterAll(async () => {
    await prisma.$disconnect();
  });

  beforeEach(async () => {
    // Clean up test data
    await prisma.vehicle.deleteMany({
      where: { registrationNumber: { startsWith: 'TEST-' } },
    });
  });

  describe('create', () => {
    it('should create vehicle in database', async () => {
      const data = {
        registrationNumber: 'TEST-123',
        make: 'Toyota',
        model: 'Corolla',
        status: 'active',
      };

      const vehicle = await repository.create(data);

      expect(vehicle.id).toBeDefined();
      expect(vehicle.registrationNumber).toBe(data.registrationNumber);

      // Verify in database
      const found = await prisma.vehicle.findUnique({
        where: { id: vehicle.id },
      });
      expect(found).toBeTruthy();
    });

    it('should enforce unique constraint on registration number', async () => {
      const data = {
        registrationNumber: 'TEST-456',
        make: 'Honda',
        model: 'Civic',
        status: 'active',
      };

      await repository.create(data);

      // Try to create duplicate
      await expect(repository.create(data)).rejects.toThrow();
    });
  });

  describe('findAll with filters', () => {
    beforeEach(async () => {
      // Seed test data
      await prisma.vehicle.createMany({
        data: [
          { registrationNumber: 'TEST-AAA', make: 'Toyota', model: 'Corolla', status: 'active' },
          { registrationNumber: 'TEST-BBB', make: 'Honda', model: 'Civic', status: 'stolen' },
          { registrationNumber: 'TEST-CCC', make: 'Toyota', model: 'Camry', status: 'active' },
        ],
      });
    });

    it('should filter by status', async () => {
      const results = await repository.findAll({ status: 'stolen' }, 0, 10);

      expect(results).toHaveLength(1);
      expect(results[0].registrationNumber).toBe('TEST-BBB');
    });

    it('should search by make', async () => {
      const results = await repository.findAll({ search: 'Toyota' }, 0, 10);

      expect(results).toHaveLength(2);
    });
  });
});
```

### Testing with Test Database

**Option 1: Separate test database**

```bash
# .env.test
DATABASE_URL="postgresql://user:password@localhost:5432/openjustice_test"
```

```typescript
// test/setup.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

beforeAll(async () => {
  // Run migrations
  await prisma.$executeRaw`CREATE DATABASE IF NOT EXISTS openjustice_test`;
});

afterAll(async () => {
  await prisma.$disconnect();
});
```

**Option 2: Transaction rollback**

```typescript
beforeEach(async () => {
  await prisma.$executeRaw`BEGIN`;
});

afterEach(async () => {
  await prisma.$executeRaw`ROLLBACK`;
});
```

## E2E Testing

End-to-end tests verify complete API workflows.

### API Endpoint Test

**test/vehicles.e2e-spec.ts:**

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';
import { PrismaService } from '../src/common/database/prisma.service';

describe('Vehicles (E2E)', () => {
  let app: INestApplication;
  let prisma: PrismaService;
  let authToken: string;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    await app.init();

    prisma = app.get<PrismaService>(PrismaService);

    // Login to get auth token
    const loginResponse = await request(app.getHttpServer())
      .post('/api/v1/auth/login')
      .send({
        badge: 'SA-00001',
        pin: '12345678',
      });

    authToken = loginResponse.body.accessToken;
  });

  afterAll(async () => {
    await app.close();
    await prisma.$disconnect();
  });

  beforeEach(async () => {
    // Clean up test data
    await prisma.vehicle.deleteMany({
      where: { registrationNumber: { startsWith: 'E2E-' } },
    });
  });

  describe('POST /vehicles', () => {
    it('should create a new vehicle', () => {
      return request(app.getHttpServer())
        .post('/api/v1/vehicles')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          registrationNumber: 'E2E-TEST-001',
          make: 'Toyota',
          model: 'Corolla',
          year: 2020,
          status: 'active',
        })
        .expect(201)
        .expect((res) => {
          expect(res.body.id).toBeDefined();
          expect(res.body.registrationNumber).toBe('E2E-TEST-001');
        });
    });

    it('should return 400 for invalid data', () => {
      return request(app.getHttpServer())
        .post('/api/v1/vehicles')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          registrationNumber: 'AB', // Too short
          make: 'Toyota',
          status: 'active',
        })
        .expect(400);
    });

    it('should return 401 without auth token', () => {
      return request(app.getHttpServer())
        .post('/api/v1/vehicles')
        .send({
          registrationNumber: 'E2E-TEST-002',
          make: 'Honda',
          status: 'active',
        })
        .expect(401);
    });
  });

  describe('GET /vehicles', () => {
    beforeEach(async () => {
      // Seed test data
      await prisma.vehicle.createMany({
        data: [
          { registrationNumber: 'E2E-AAA', make: 'Toyota', model: 'Corolla', status: 'active' },
          { registrationNumber: 'E2E-BBB', make: 'Honda', model: 'Civic', status: 'stolen' },
        ],
      });
    });

    it('should return paginated list', () => {
      return request(app.getHttpServer())
        .get('/api/v1/vehicles')
        .set('Authorization', `Bearer ${authToken}`)
        .query({ page: 1, limit: 10 })
        .expect(200)
        .expect((res) => {
          expect(res.body.data).toBeInstanceOf(Array);
          expect(res.body.pagination).toBeDefined();
          expect(res.body.pagination.total).toBeGreaterThanOrEqual(2);
        });
    });

    it('should filter by status', () => {
      return request(app.getHttpServer())
        .get('/api/v1/vehicles')
        .set('Authorization', `Bearer ${authToken}`)
        .query({ status: 'stolen' })
        .expect(200)
        .expect((res) => {
          expect(res.body.data).toHaveLength(1);
          expect(res.body.data[0].status).toBe('stolen');
        });
    });
  });

  describe('GET /vehicles/:id', () => {
    let vehicleId: string;

    beforeEach(async () => {
      const vehicle = await prisma.vehicle.create({
        data: {
          registrationNumber: 'E2E-DETAIL',
          make: 'Toyota',
          model: 'Camry',
          status: 'active',
        },
      });
      vehicleId = vehicle.id;
    });

    it('should return vehicle details', () => {
      return request(app.getHttpServer())
        .get(`/api/v1/vehicles/${vehicleId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200)
        .expect((res) => {
          expect(res.body.id).toBe(vehicleId);
          expect(res.body.registrationNumber).toBe('E2E-DETAIL');
        });
    });

    it('should return 404 for non-existent vehicle', () => {
      return request(app.getHttpServer())
        .get('/api/v1/vehicles/00000000-0000-0000-0000-000000000000')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(404);
    });
  });

  describe('PATCH /vehicles/:id', () => {
    let vehicleId: string;

    beforeEach(async () => {
      const vehicle = await prisma.vehicle.create({
        data: {
          registrationNumber: 'E2E-UPDATE',
          make: 'Honda',
          model: 'Civic',
          status: 'active',
        },
      });
      vehicleId = vehicle.id;
    });

    it('should update vehicle', () => {
      return request(app.getHttpServer())
        .patch(`/api/v1/vehicles/${vehicleId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send({ color: 'Blue' })
        .expect(200)
        .expect((res) => {
          expect(res.body.color).toBe('Blue');
        });
    });
  });

  describe('DELETE /vehicles/:id', () => {
    let vehicleId: string;

    beforeEach(async () => {
      const vehicle = await prisma.vehicle.create({
        data: {
          registrationNumber: 'E2E-DELETE',
          make: 'Ford',
          model: 'Focus',
          status: 'active',
        },
      });
      vehicleId = vehicle.id;
    });

    it('should delete vehicle', async () => {
      await request(app.getHttpServer())
        .delete(`/api/v1/vehicles/${vehicleId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);

      // Verify deletion
      const deleted = await prisma.vehicle.findUnique({
        where: { id: vehicleId },
      });
      expect(deleted).toBeNull();
    });
  });
});
```

## Test Coverage

### Generate Coverage Report

```bash
npm run test:cov
```

**Output:**

```
----------------------|---------|----------|---------|---------|-------------------
File                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
----------------------|---------|----------|---------|---------|-------------------
All files             |   85.23 |    78.45 |   88.12 |   86.34 |
 vehicles             |   92.45 |    85.67 |   95.12 |   93.21 |
  vehicles.service.ts |   92.45 |    85.67 |   95.12 |   93.21 | 145,167-169
----------------------|---------|----------|---------|---------|-------------------
```

### Coverage Goals

- **Statements:** >80%
- **Branches:** >75%
- **Functions:** >80%
- **Lines:** >80%

### Viewing Coverage Report

```bash
# Generate and open HTML report
npm run test:cov
open coverage/lcov-report/index.html
```

## Mocking Strategies

### Mock Repository

```typescript
const mockRepository = {
  findById: jest.fn(),
  create: jest.fn(),
  update: jest.fn(),
  delete: jest.fn(),
};
```

### Mock External Service

```typescript
const mockS3Service = {
  uploadFile: jest.fn().mockResolvedValue({
    url: 'https://s3.example.com/file.jpg',
    key: 'uploads/file.jpg',
  }),
  deleteFile: jest.fn().mockResolvedValue(true),
};
```

### Mock Prisma Client

```typescript
const mockPrisma = {
  vehicle: {
    findUnique: jest.fn(),
    findMany: jest.fn(),
    create: jest.fn(),
    update: jest.fn(),
    delete: jest.fn(),
  },
  auditLog: {
    create: jest.fn(),
  },
};
```

### Spy on Methods

```typescript
it('should call audit log', async () => {
  const auditSpy = jest.spyOn(service as any, 'logAudit');

  await service.create(dto, 'officer-id');

  expect(auditSpy).toHaveBeenCalledWith(
    'officer-id',
    'create',
    expect.any(String),
    expect.any(Object),
  );
});
```

## Testing Patterns

### Test Data Builders

```typescript
class VehicleBuilder {
  private data = {
    registrationNumber: 'TEST-001',
    make: 'Toyota',
    model: 'Corolla',
    year: 2020,
    status: 'active',
  };

  withRegistration(registrationNumber: string) {
    this.data.registrationNumber = registrationNumber;
    return this;
  }

  withStatus(status: string) {
    this.data.status = status;
    return this;
  }

  build() {
    return this.data;
  }
}

// Usage
const vehicle = new VehicleBuilder()
  .withRegistration('TEST-002')
  .withStatus('stolen')
  .build();
```

### Test Fixtures

```typescript
// test/fixtures/vehicles.fixture.ts
export const vehicleFixtures = {
  valid: {
    registrationNumber: 'ABC-123',
    make: 'Toyota',
    model: 'Corolla',
    status: 'active',
  },
  stolen: {
    registrationNumber: 'XYZ-789',
    make: 'Honda',
    model: 'Civic',
    status: 'stolen',
  },
};

// Usage
import { vehicleFixtures } from '../fixtures/vehicles.fixture';

it('should create active vehicle', async () => {
  const result = await service.create(vehicleFixtures.valid, 'officer-id');
  // ...
});
```

## Debugging Tests

### Run Single Test

```bash
# Run specific test file
npm test -- vehicles.service.spec.ts

# Run specific test suite
npm test -- -t "VehiclesService"

# Run specific test case
npm test -- -t "should create vehicle successfully"
```

### Debug Mode

```bash
# Start debugger
npm run test:debug

# In Chrome, navigate to:
# chrome://inspect
```

### Console Logging

```typescript
it('should debug test', async () => {
  console.log('Test data:', testData);

  const result = await service.create(testData);

  console.log('Result:', result);
});
```

## Best Practices Summary

✅ **Do:**
- Write tests for all new features
- Test both success and error cases
- Use descriptive test names
- Keep tests independent (no shared state)
- Mock external dependencies
- Use beforeEach/afterEach for setup/cleanup
- Aim for >80% code coverage
- Test edge cases and boundary conditions

❌ **Don't:**
- Skip writing tests
- Test implementation details
- Share mutable state between tests
- Use real external services in tests
- Write flaky tests (inconsistent results)
- Ignore failing tests
- Over-mock (test becomes meaningless)

## Next Steps

- **[Code Style](./code-style.md)** - Follow conventions
- **[Contributing](./contributing.md)** - Submit your code
- **[Troubleshooting](/05-guides/troubleshooting/common-errors.md)** - Fix test issues
