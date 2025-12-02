# Your Project - AI Coding Instructions

> **📋 Template Note**: This is a template file. Customize it for your project's specific needs.
> Delete this note when you've customized the file for your project.

## 🏗️ Architecture Overview

<!-- Describe your project's architecture here -->

**[Your Project Name]** is a [describe your project type and stack].

### Core Architecture Patterns

- **[Pattern 1]**: Description of pattern
- **[Pattern 2]**: Description of pattern
- **[Pattern 3]**: Description of pattern

**Key Entry Points:**

- Main application: `path/to/main/entry.ts`
- API: `path/to/api/entry.ts`
- Shared types: `path/to/shared/types.ts`

## 🛠️ Development Workflow

### Build & Development Commands

```bash
# Primary development workflow
npm run dev           # Development mode
npm run build         # Production build
npm run test          # Run tests

# Quality gates - ALWAYS run before commits
npm run lint          # Linting
npm run typecheck     # TypeScript validation
npm run test          # Test suite
```

### Testing

- Press `F5` in VS Code to launch debug mode
- Tests are located in `path/to/tests/`

## 📋 Project-Specific Conventions

### Strict Type Safety

<!-- Add your type safety rules -->

- **NO `any` types** - use proper typing
- Use strict TypeScript configuration
- All function parameters and returns should be typed

### Import Patterns

```typescript
// Example import patterns for your project
import { Service } from '@your-org/services';
import { Component } from '@your-org/components';
import { util } from '../utils/helpers';
```

### Code Style

<!-- Add your code style rules -->

- [Your coding conventions]
- [Your naming conventions]
- [Your file organization rules]

### Framework Standards

<!-- Add framework-specific rules -->

**If using React:**
- Functional components with hooks
- Props interfaces defined above component
- Use React.memo for optimization

**If using Angular:**
- Standalone components only - no NgModules
- Control flow: Use `@if`, `@for`, `@switch`
- Signals: Prefer `input()`, `output()`, `viewChild()`
- Change detection: OnPush required

**If using NestJS:**
- Use decorators for DI
- Controllers should be thin
- Business logic in services

### Service Architecture

<!-- Describe your service patterns -->

- **DI Pattern**: [How dependency injection works]
- **Initialization Order**: [Service initialization order]
- **Error Handling**: [How errors should be handled]

## 🔄 Communication Patterns

<!-- Describe how components communicate -->

### Example: API Communication

```typescript
// Example of your project's communication pattern
const response = await apiClient.get('/endpoint');
```

### Example: Event Handling

```typescript
// Example of your project's event handling pattern
eventBus.emit('event:name', payload);
```

## 🎯 Key Integration Points

<!-- Describe important integration points -->

### External Services

- **Database**: [Your database and ORM/ODM]
- **Authentication**: [Your auth provider]
- **API**: [Your API structure]

### Configuration

- Configuration files location: `config/`
- Environment variables: `.env`

## 📦 Module/Library Boundaries

<!-- Describe your project's module structure -->

### Core Modules

- `core/`: Core business logic
- `shared/`: Shared utilities and types
- `features/`: Feature modules

### Library Structure (if monorepo)

- `libs/[lib-name]/`: Description

## 🚨 Quality Gates

### Code Size Limits

- Services: <200 lines
- Modules: <500 lines  
- Functions: <30 lines

### Testing Requirements

- Minimum 80% coverage
- Mock external dependencies
- Integration tests for critical paths

### Build Configuration

- Development: Source maps enabled
- Production: Minified, no source maps

---

## 📚 Additional Resources

### Agent Workflow & Task Management

This file focuses on **technical architecture and coding patterns**. The AI agents will use this context to:

- Generate code that follows your conventions
- Make architecture decisions aligned with your patterns
- Avoid anti-patterns specific to your project

### Separation of Concerns

- **copilot-instructions.md** (this file): Technical architecture, coding patterns, project-specific conventions
- **agents**: Specialized personas that know how to handle different aspects of development
- **prompts**: Phase-specific instructions for the orchestrated workflow

---

## 🔧 Customization Checklist

When setting up this file for your project, update:

- [ ] Architecture overview with your actual stack
- [ ] Build commands for your project
- [ ] Type safety rules
- [ ] Import patterns
- [ ] Framework-specific standards
- [ ] Service architecture patterns
- [ ] Communication patterns
- [ ] Integration points
- [ ] Module boundaries
- [ ] Quality gates

The more specific you are, the better the AI will understand your project!
