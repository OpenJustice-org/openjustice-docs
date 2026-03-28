# Contributing guide

This guide covers the development workflow and contribution process for OpenJustice.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Git Workflow](#git-workflow)
- [Pull Request Process](#pull-request-process)
- [Code Review Guidelines](#code-review-guidelines)
- [Commit Message Conventions](#commit-message-conventions)
- [Branch Naming](#branch-naming)
- [Best Practices](#best-practices)

## Getting Started

### Prerequisites

Before contributing, ensure you have:

- Node.js 18+ installed
- PostgreSQL 15+ installed and running
- Git 2.30+ installed
- Familiarity with TypeScript, NestJS, and Prisma

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork:**

```bash
git clone https://github.com/YOUR_USERNAME/openjustice.git
cd openjustice
```

3. **Add upstream remote:**

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/openjustice.git
git remote -v
```

### Setup Development Environment

```bash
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

## Development Workflow

### 1. Check for Existing Issues

Before starting work:

- Search existing issues: https://github.com/OWNER/openjustice/issues
- Comment on the issue to claim it
- If no issue exists, create one describing your proposed changes

### 2. Stay Synchronized

Keep your fork up to date:

```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream main into your local main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

### 3. Create a Feature Branch

```bash
# Create and switch to a new branch
git checkout -b feat/your-feature-name

# Examples:
git checkout -b feat/add-vehicle-search
git checkout -b fix/case-number-generation
git checkout -b docs/update-api-reference
```

### 4. Make Your Changes

Follow our coding standards:

- Read [Code Style Guide](./code-style.md)
- Write tests for new features
- Update documentation
- Follow project structure patterns

### 5. Test Your Changes

```bash
# Run linter
npm run lint

# Run tests
npm test

# Run E2E tests
npm run test:e2e

# Build to catch compilation errors
npm run build
```

### 6. Commit Your Changes

Follow our [commit message conventions](#commit-message-conventions):

```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat(vehicles): add search by registration number"
```

### 7. Push to Your Fork

```bash
git push origin feat/your-feature-name
```

### 8. Create Pull Request

1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select base: `main` ← compare: `feat/your-feature-name`
4. Fill out the PR template
5. Submit the pull request

## Git Workflow

### Branching Strategy

We use **GitHub Flow** (simplified Git Flow):

```
main (production-ready)
  ↑
  feat/feature-name
  fix/bug-name
  docs/documentation-update
  refactor/code-improvement
```

**Key points:**
- `main` is always deployable
- Feature branches are short-lived
- All changes go through pull requests
- No direct commits to `main`

### Branch Types

| Prefix | Purpose | Example |
|--------|---------|---------|
| `feat/` | New features | `feat/add-vehicle-module` |
| `fix/` | Bug fixes | `fix/case-status-transition` |
| `docs/` | Documentation | `docs/update-api-guide` |
| `refactor/` | Code refactoring | `refactor/extract-validation` |
| `test/` | Test additions/updates | `test/add-vehicle-service-tests` |
| `chore/` | Maintenance tasks | `chore/update-dependencies` |

### Working on a Branch

```bash
# Switch to your branch
git checkout feat/your-feature

# Make changes and commit
git add .
git commit -m "feat: implement feature X"

# Keep branch updated with main
git fetch upstream
git rebase upstream/main

# Push to your fork (use --force-with-lease after rebase)
git push origin feat/your-feature --force-with-lease
```

### Rebasing vs Merging

**Use rebase** to keep history clean:

```bash
# Update your branch with latest main
git checkout feat/your-feature
git fetch upstream
git rebase upstream/main

# Resolve conflicts if any
# Then continue
git rebase --continue

# Force push (with safety check)
git push origin feat/your-feature --force-with-lease
```

**Never rebase** branches others are working on!

## Pull Request Process

### Before Creating PR

Checklist:

- [ ] Code follows style guidelines
- [ ] Tests pass: `npm test`
- [ ] Build succeeds: `npm run build`
- [ ] Linter passes: `npm run lint`
- [ ] Documentation is updated
- [ ] Commit messages follow conventions
- [ ] Branch is up to date with main

### PR Title Format

Follow commit message format:

```
<type>(<scope>): <description>

Examples:
feat(vehicles): add vehicle search endpoint
fix(cases): resolve case number duplicate issue
docs(api): update vehicle API documentation
```

### PR Description Template

```markdown
## Description
Brief description of changes made.

## Motivation and Context
Why is this change required? What problem does it solve?

## Type of Change
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## How Has This Been Tested?
Describe the tests you ran to verify your changes.

- [ ] Unit tests
- [ ] Integration tests
- [ ] E2E tests
- [ ] Manual testing

## Checklist
- [ ] My code follows the code style of this project
- [ ] I have updated the documentation accordingly
- [ ] I have added tests to cover my changes
- [ ] All new and existing tests pass
- [ ] My changes generate no new warnings
- [ ] I have checked my code and corrected any misspellings

## Screenshots (if applicable)
Add screenshots to help explain your changes.

## Related Issues
Closes #123
Related to #456
```

### PR Size Guidelines

**Keep PRs small and focused:**

- **Small:** < 200 lines changed ✅ Ideal
- **Medium:** 200-500 lines ⚠️ Acceptable
- **Large:** > 500 lines ❌ Split into smaller PRs

**Large PRs take longer to review and are more likely to have issues.**

### Draft Pull Requests

Use draft PRs for work in progress:

```bash
# Create draft PR on GitHub
gh pr create --draft --title "WIP: Add vehicle search" --body "Work in progress"

# Convert to ready for review when done
gh pr ready
```

## Code Review Guidelines

### For Authors

**Responding to feedback:**

- Be open to feedback and constructive criticism
- Respond promptly to review comments
- Make requested changes or explain why not
- Re-request review after making changes
- Thank reviewers for their time

**Making changes:**

```bash
# Make requested changes
git add .
git commit -m "fix: address review feedback"

# Push to update PR
git push origin feat/your-feature
```

### For Reviewers

**What to look for:**

1. **Correctness**
   - Does the code do what it's supposed to?
   - Are there any logical errors?
   - Are edge cases handled?

2. **Code Quality**
   - Follows style guidelines?
   - Proper error handling?
   - Adequate test coverage?
   - Clear and maintainable?

3. **Architecture**
   - Follows established patterns?
   - Proper separation of concerns?
   - No unnecessary dependencies?

4. **Security**
   - No security vulnerabilities?
   - Input validation present?
   - No exposed secrets?

5. **Performance**
   - Efficient algorithms?
   - Proper database indexing?
   - No N+1 queries?

6. **Documentation**
   - Code is self-documenting?
   - Complex logic is commented?
   - API documentation updated?

**Review comments:**

- Be constructive and respectful
- Explain the "why" behind suggestions
- Use conventional comment prefixes:
  - `nit:` Minor suggestion (non-blocking)
  - `question:` Seeking clarification
  - `suggestion:` Proposal for improvement
  - `issue:` Problem that must be addressed

**Example comments:**

```
✅ Good:
"nit: Consider extracting this validation into a separate method for reusability."
"question: Should we handle the case where officerId is null?"
"suggestion: We could use a transaction here to ensure data consistency."

❌ Bad:
"This is wrong."
"Why did you do it this way?"
"Rewrite this."
```

### Approval Process

**Requirements for merge:**

1. At least 1 approval from maintainers
2. All CI checks passing
3. No merge conflicts
4. Branch up to date with main

**Maintainer responsibilities:**

- Review PRs within 2 business days
- Provide clear, actionable feedback
- Merge approved PRs promptly

## Commit Message Conventions

We follow **Conventional Commits** specification.

### Format

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

### Types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(vehicles): add search endpoint` |
| `fix` | Bug fix | `fix(cases): resolve status transition bug` |
| `docs` | Documentation | `docs(api): update authentication guide` |
| `style` | Code style (no logic change) | `style: format code with Prettier` |
| `refactor` | Code refactoring | `refactor(auth): extract JWT validation` |
| `test` | Adding/updating tests | `test(vehicles): add unit tests` |
| `chore` | Maintenance | `chore: update dependencies` |
| `perf` | Performance improvement | `perf(cases): optimize query` |
| `ci` | CI/CD changes | `ci: add GitHub Actions workflow` |
| `build` | Build system changes | `build: update webpack config` |
| `revert` | Revert previous commit | `revert: feat(vehicles): add search` |

### Scope

Scope represents the module affected:

- `vehicles`
- `cases`
- `persons`
- `auth`
- `evidence`
- `api`
- `db`
- `deps`

### Subject

- Use imperative mood: "add" not "added" or "adds"
- Don't capitalize first letter
- No period at the end
- Limit to 50 characters

### Body

- Explain **what** and **why**, not how
- Wrap at 72 characters
- Separate from subject with blank line

### Footer

- Reference issues: `Closes #123`, `Fixes #456`
- Note breaking changes: `BREAKING CHANGE: description`

### Examples

**Simple commit:**
```
feat(vehicles): add vehicle search by registration
```

**With body:**
```
feat(vehicles): add vehicle search by registration

Implements fuzzy search to help officers find vehicles even with
partial or slightly incorrect registration numbers.

Closes #123
```

**Breaking change:**
```
feat(api): change vehicle response format

BREAKING CHANGE: Vehicle API now returns owner object instead of ownerId.
Update client code to use vehicle.owner.id instead of vehicle.ownerId.
```

**Bug fix:**
```
fix(cases): resolve case number generation race condition

Add database-level sequence to prevent duplicate case numbers when
multiple officers create cases simultaneously.

Fixes #456
```

## Best Practices

### Code Quality

✅ **Do:**
- Write self-documenting code
- Add tests for all new features
- Keep functions small and focused
- Handle errors appropriately
- Log important operations
- Validate all inputs

❌ **Don't:**
- Skip writing tests
- Commit commented-out code
- Leave TODO comments without issues
- Commit console.log statements
- Commit secrets or credentials
- Make unrelated changes in one PR

### Testing

✅ **Do:**
- Write unit tests for services
- Write integration tests for repositories
- Write E2E tests for critical flows
- Test error conditions
- Mock external dependencies
- Aim for >80% code coverage

❌ **Don't:**
- Skip testing error cases
- Use real databases in unit tests
- Write flaky tests
- Test implementation details

### Documentation

✅ **Do:**
- Update API documentation
- Add JSDoc for public APIs
- Update README if needed
- Document breaking changes
- Include code examples

❌ **Don't:**
- Leave outdated documentation
- Assume code is self-explanatory
- Forget to document limitations

### Git Hygiene

✅ **Do:**
- Make atomic commits (one logical change per commit)
- Write clear commit messages
- Keep branches up to date
- Delete merged branches
- Use meaningful branch names

❌ **Don't:**
- Make massive commits
- Use generic messages ("fix", "update")
- Commit directly to main
- Leave stale branches

## Getting Help

If you need assistance:

1. **Documentation:** Check the docs
2. **Issues:** Search existing issues for similar questions
3. **Discussions:** Use GitHub Discussions for questions
4. **Discord/Slack:** Join our community chat (if available)

## Recognition

Contributors will be:

- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Credited in documentation

Thank you for contributing to OpenJustice!

## Next Steps

- **[Project Structure](./project-structure.md)** - Understand the codebase
- **[Creating Modules](./creating-modules.md)** - Add new features
- **[Code Style](./code-style.md)** - Follow conventions
- **[Testing](./testing.md)** - Write quality tests
