# Development guide

Documentation for developers contributing to OpenJustice.

## Overview

The OpenJustice is a modern, scalable system built with:

- **Backend:** NestJS 11 with TypeScript 5
- **Frontend:** Next.js 16 with React 19
- **Database:** PostgreSQL 15+ with Prisma 7 ORM
- **Architecture:** Clean architecture with service-repository pattern
- **Testing:** Jest for unit/integration tests, Playwright for E2E

## Topics

### Core development topics

1. **[Project Structure](./project-structure.md)**
   - Codebase organization
   - Navigation through the 187+ backend files
   - Frontend component architecture (69 reusable components)
   - Key directories and their purposes

2. **[Creating Modules](./creating-modules.md)**
   - Adding new NestJS modules
   - Following established patterns and conventions
   - Repository, service, and controller implementation
   - DTO creation and validation

3. **[Database Migrations](./database-migrations.md)**
   - Prisma 7 migration workflow
   - Creating and applying migrations
   - Schema best practices
   - Handling production migrations safely

4. **[Testing](./testing.md)**
   - Unit testing with Jest
   - Integration testing strategies
   - E2E testing with Playwright
   - Test coverage and best practices

5. **[Code Style](./code-style.md)**
   - ESLint configuration and rules
   - Prettier formatting standards
   - TypeScript conventions
   - Naming conventions and patterns

6. **[Contributing](./contributing.md)**
   - Git workflow and branching strategy
   - Pull request process
   - Code review guidelines
   - Commit message conventions

## Getting Started

If you're new to the project:

1. **Start with [Project Structure](./project-structure.md)** to understand how the codebase is organized
2. **Review [Code Style](./code-style.md)** to learn our conventions
3. **Read [Contributing](./contributing.md)** before making your first PR
4. **Follow [Creating Modules](./creating-modules.md)** when adding new features

## Development Environment

### Prerequisites

- Node.js 18+ (LTS recommended)
- PostgreSQL 15+
- Redis 7+ (optional, for queues)
- Git 2.30+

### Quick Setup

```bash
# Clone the repository
git clone <repository-url>
cd openjustice

# Backend setup
cd openjustice-server
npm install
cp .env.example .env
# Edit .env with your database credentials

# Run migrations
npx prisma generate
npx prisma db push
npx prisma db seed

# Start development server
npm run start:dev

# Frontend setup (in new terminal)
cd ../openjustice-client
npm install
cp .env.example .env.local
npm run dev
```

### Development Tools

- **VS Code** (recommended) with extensions:
  - ESLint
  - Prettier
  - Prisma
  - TypeScript
- **Postman/Insomnia** for API testing
- **pgAdmin/TablePlus** for database management
- **Git GUI** (optional): GitKraken, SourceTree, or GitHub Desktop

## Key principles

### 1. Clean architecture

The project follows a strict layered architecture:

```
Controller → Service → Repository → Database
```

- **Controllers:** Handle HTTP requests/responses only
- **Services:** Contain all business logic
- **Repositories:** Perform database operations only
- **DTOs:** Validate input/output data

### 2. Type safety

- Use TypeScript everywhere
- Define interfaces and types explicitly
- Use Prisma type generation
- Avoid `any` types (exceptions documented)

### 3. Testing

- Write tests for all new features
- Maintain >80% code coverage for services
- Test edge cases and error conditions
- Use mocks for external dependencies

### 4. Documentation

- Document all public APIs with JSDoc
- Update README files when adding features
- Include code examples in documentation
- Keep API documentation synchronized

### 5. Security

- Never commit secrets or credentials
- Use environment variables for configuration
- Validate all user inputs
- Implement proper authentication/authorization
- Log security-relevant events

## Development Workflow

### Daily Development

```bash
# Update your local repository
git pull origin main

# Create a feature branch
git checkout -b feat/your-feature-name

# Make your changes
# ...

# Run linter
npm run lint

# Run tests
npm test

# Commit changes
git add .
git commit -m "feat: add your feature description"

# Push to remote
git push origin feat/your-feature-name

# Create pull request on GitHub
```

### Before Committing

Always run these checks:

```bash
# Lint your code
npm run lint

# Run tests
npm test

# Build to catch compilation errors
npm run build

# Format code
npm run format
```

## Common tasks

### Adding a new API endpoint

1. Create DTOs in `dto/` directory
2. Add method to repository
3. Implement service logic
4. Create controller endpoint
5. Add tests
6. Update API documentation

### Modifying the database schema

1. Edit `prisma/schema.prisma`
2. Run `npx prisma format`
3. Create migration: `npx prisma migrate dev --name your-change`
4. Update repositories to use new fields
5. Run tests

### Fixing a bug

1. Write a failing test that reproduces the bug
2. Fix the bug
3. Verify the test passes
4. Add regression tests if needed
5. Update documentation if behavior changed

## Resources

### Internal Documentation

- [Architecture Overview](/03-architecture/overview.md)
- [API Reference](/04-api-reference/README.md)
- [Deployment Guide](/05-guides/deployment/README.md)
- [Troubleshooting](/05-guides/troubleshooting/README.md)

### External Resources

- [NestJS Documentation](https://docs.nestjs.com/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Next.js Documentation](https://nextjs.org/docs)

## Getting Help

If you run into issues:

1. Check the [Troubleshooting Guide](/05-guides/troubleshooting/README.md)
2. Search existing GitHub issues
3. Ask in the development Discord/Slack channel
4. Create a new GitHub issue with detailed information

## Best Practices

### Code organization

- Keep files small and focused (< 300 lines)
- Group related functionality in modules
- Use clear, descriptive names
- Follow single responsibility principle

### Error handling

- Use custom exception classes
- Provide meaningful error messages
- Log errors appropriately
- Handle edge cases

### Performance

- Optimize database queries
- Use pagination for large datasets
- Add caching where appropriate
- Profile performance-critical code

### Security

- Validate all inputs
- Sanitize outputs
- Use parameterized queries (Prisma handles this)
- Add rate limiting
- Follow OWASP guidelines

## Next steps

- **New contributors:** Start with [Project Structure](./project-structure.md)
- **Building features:** See [Creating Modules](./creating-modules.md)
- **Database changes:** Read [Database Migrations](./database-migrations.md)
- **Writing tests:** Review [Testing](./testing.md)
