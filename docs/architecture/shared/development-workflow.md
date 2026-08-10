---
title: Development Workflow
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Development Workflow {#h_8537f6678a}

## 🔄 Turborepo Configuration {#h_f1f1902aed}

The monorepo uses Turborepo for efficient task orchestration and caching across packages and applications.

## 🏗 Turborepo Task Pipeline {#h_d6dccae036}

### Core Configuration {#h_2c10fb117a}

```json
// turbo.json
{
  "$schema": "https://turborepo.com/schema.json",
  "ui": "tui",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": ["dist/**"]
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "check-types": {
      "dependsOn": ["^build"]
    },
    "start": {
      "cache": false,
      "persistent": true
    },
    "watch": {
      "cache": false,
      "persistent": true
    },
    "test": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"]
    }
  }
}
```

### Task Dependencies {#h_9bca65f848}

- **Build Pipeline**: Shared packages build before applications
- **Type Checking**: Depends on built packages for type resolution
- **Testing**: Requires built dependencies
- **Linting**: Runs independently with dependency chain

## 📦 Workspace Structure {#h_1f0052c5a7}

### Yarn Workspaces {#h_6001689171}

```json
// package.json
{
  "workspaces": ["apps/*", "packages/*"],
  "packageManager": "yarn@4.9.2"
}
```

### Current Workspaces {#h_e6be716167}

```text
lfx-one/
├── apps/
│   └── lfx-one/              # Angular application
└── packages/
    └── shared/               # Shared interfaces and constants
```

## 🛠 Development Commands {#h_c556583af7}

### Root-Level Commands {#h_87beab3bd6}

```bash
# Build all packages and applications
yarn build

# Start development servers
yarn start

# Run linting across all workspaces
yarn lint

# Run tests across all workspaces
yarn test

# Type checking across all workspaces
yarn check-types

# Watch mode for development
yarn watch

# Format code with Prettier
yarn format
```

### Production Commands {#h_2f35abcaf4}

```bash
# Start production server with PM2
yarn start:prod

# Stop production server
yarn stop:prod

# Restart production server
yarn restart:prod

# Zero-downtime reload
yarn reload:prod

# View production logs
yarn logs:prod
```

## 🔄 Development Workflow {#h_4739e46e4f}

### Typical Development Flow {#h_cee89a76d5}

1. **Install Dependencies**
2. **Build Shared Packages**
3. **Start Development Server**
4. **Make Changes and Test**

### Shared Package Development {#h_f7bc258cf7}

When working on shared packages:

```bash
# Navigate to shared package
cd packages/shared

# Watch for changes and rebuild
yarn watch

# In another terminal, start the app
cd ../../
yarn start
```

## 🎯 Task Execution Strategy {#h_bbe5686616}

### Parallel Execution {#h_2ddfb45d9f}

Turborepo runs tasks in parallel when possible:

```bash
# These run in parallel across workspaces
yarn lint    # Lints all packages simultaneously
yarn test    # Tests all packages simultaneously
```

### Dependency-Based Execution {#h_af56d5ec1f}

```bash
# These respect dependency order
yarn build          # Builds shared packages first, then apps
yarn check-types    # Type checks after dependencies are built
```

## 📊 Caching Strategy {#h_c2586c608f}

### Build Caching {#h_279423f62e}

```json
{
  "build": {
    "outputs": ["dist/**"], // Cache build outputs
    "inputs": ["$TURBO_DEFAULT$", ".env*"] // Invalidate on file changes
  }
}
```

### Cache Benefits {#h_8854ba5910}

- **Faster Builds**: Skip unchanged packages
- **CI/CD Optimization**: Share cache across environments
- **Development Speed**: Incremental builds

### Non-Cached Tasks {#h_7afb79056b}

```json
{
  "start": {
    "cache": false, // Development server shouldn't be cached
    "persistent": true // Long-running process
  }
}
```

## 🔧 TypeScript Configuration {#h_7b4c419f5c}

### Shared TypeScript Config {#h_85ac8f443d}

Projects inherit from shared configuration:

```json
// packages/shared/tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "declaration": true,
    "declarationMap": true,
    "outDir": "./dist"
  }
}
```

### Application TypeScript Config {#h_4767ed1102}

```json
// apps/lfx-one/tsconfig.json
{
  "extends": "./tsconfig.app.json",
  "compilerOptions": {
    "paths": {
      "@lfx-one/shared": ["../../packages/shared/src/index.ts"],
      "@lfx-one/shared/*": ["../../packages/shared/src/*"]
    }
  }
}
```

## 📋 Dependency Management {#h_09c797212a}

### Package Dependencies {#h_12548e63eb}

```json
// Root package.json
{
  "devDependencies": {
    "prettier": "^3.6.2",
    "turbo": "^2.5.4",
    "typescript": "5.8.3"
  },
  "engines": {
    "node": ">=22"
  }
}
```

### Workspace Dependencies {#h_79407ba2da}

```json
// apps/lfx-one/package.json
{
  "dependencies": {
    "@lfx-one/shared": "workspace:*"
  }
}
```

## 🔄 Version Management {#h_1ea958cab7}

### Workspace Versioning {#h_f9cc56837d}

- **Independent Versioning**: Each package has its own version
- **Workspace Protocol**: Use `workspace:*` for local dependencies
- **Semantic Versioning**: Follow semver for all packages

### Release Process {#h_061dece219}

1. Update package versions
2. Build all packages
3. Run tests
4. Commit and tag
5. Deploy applications

## 🔐 Code Quality and Compliance {#h_e017aac7cc}

### License Header Requirements {#h_50d6ba38a4}

All source code files must include the appropriate license header:

```bash
# Check license headers
./check-headers.sh
```

**Required Format:**

```typescript
// Copyright The Linux Foundation and each contributor to LFX.
// SPDX-License-Identifier: MIT
```

### Pre-commit Hooks {#h_49c3378d09}

The repository uses Husky for pre-commit hooks that automatically run:

1. **License Header Check** - Ensures all files have proper headers
2. **Linting** - Runs ESLint and Prettier
3. **Type Checking** - Verifies TypeScript types
4. **Format Check** - Ensures consistent code formatting

```bash
# Pre-commit hooks run automatically on commit
git commit -m "your changes"

# To bypass pre-commit hooks (not recommended)
git commit -m "your changes" --no-verify
```

### CI/CD Integration {#h_6f6a370e61}

- **License Header Check**: Automated workflow validates headers on PRs
- **Quality Checks**: Separate workflow for linting, testing, and building
- **Automated Enforcement**: PRs cannot be merged without passing all checks

## 🎯 Best Practices {#h_15b852b8de}

### Development Guidelines {#h_132da1ce19}

1. **License Headers**: Ensure all new files have proper license headers
2. **Shared Package First**: Build shared packages before applications
3. **Type Safety**: Always run type checking before commits
4. **Linting**: Maintain consistent code style
5. **Testing**: Run tests in affected packages
6. **Incremental Builds**: Leverage Turborepo caching

### Performance Optimization {#h_e3694866c5}

```bash
# Run only affected packages (future feature)
yarn build --filter=...HEAD^

# Parallel execution
yarn build --parallel

# Remote caching (in CI/CD)
yarn build --remote-cache
```

## 🔧 Troubleshooting {#h_ba3b06de82}

### Common Issues {#h_ecf81432b4}

```bash
# Clear Turborepo cache
npx turbo prune

# Reinstall dependencies
rm -rf node_modules packages/*/node_modules apps/*/node_modules
yarn install

# Force rebuild shared packages
cd packages/shared
rm -rf dist
yarn build
```

### Build Issues {#h_5b1a01d53c}

```bash
# Check dependency graph
npx turbo build --graph

# Verbose build output
npx turbo build --verbose

# Build specific package
npx turbo build --filter=@lfx-one/shared
```

## 📈 Monitoring and Analytics {#h_91d682b8c7}

### Task Performance {#h_c52227f1b4}

Turborepo provides insights into task performance:

```bash
# Task timing information
yarn build --profile

# Task dependency visualization
yarn build --graph
```

### Cache Hit Rates {#h_09ca517465}

Monitor cache effectiveness:

- High cache hit rates indicate efficient incremental builds
- Low cache hit rates suggest configuration issues

This development workflow provides efficient monorepo management with fast builds and reliable dependency handling — Turborepo task orchestration, Yarn 4 workspaces, TypeScript path mapping, parallel task execution, and local build caching.
