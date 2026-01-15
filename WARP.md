# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a NestJS TypeScript backend application for an ideas management system. NestJS is a progressive Node.js framework that uses decorators and dependency injection patterns.

## Development Commands

### Setup
```bash
yarn install
```

### Running the Application
```bash
yarn start              # Standard start
yarn start:dev          # Watch mode (auto-reload on changes)
yarn start:debug        # Debug mode with watch
yarn start:prod         # Production mode
```

The application runs on port 3000 by default (configurable via `PORT` environment variable).

### Building
```bash
yarn build              # Compiles TypeScript to dist/
```

### Testing
```bash
yarn test               # Run unit tests
yarn test:watch         # Run tests in watch mode
yarn test:cov           # Run tests with coverage
yarn test:e2e           # Run end-to-end tests
yarn test:debug         # Debug tests
```

### Code Quality
```bash
yarn lint               # Run ESLint with auto-fix
yarn format             # Format code with Prettier
```

## Architecture

### Module System
NestJS uses a modular architecture where functionality is organized into modules. Each module can have:
- **Controllers**: Handle HTTP requests and return responses (decorated with `@Controller()`)
- **Services/Providers**: Contain business logic (decorated with `@Injectable()`)
- **Modules**: Bundle controllers and providers together (decorated with `@Module()`)

The root module is `AppModule` in `src/app.module.ts`, which imports all feature modules.

### Key Files
- `src/main.ts`: Application entry point that bootstraps the NestJS application
- `src/app.module.ts`: Root module that orchestrates the application structure
- `src/**/*.controller.ts`: Handle HTTP routing and request/response
- `src/**/*.service.ts`: Business logic and data manipulation
- `src/**/*.module.ts`: Module definitions that group related functionality

### Testing Structure
- Unit tests: Co-located with source files as `*.spec.ts`
- E2E tests: Located in `test/` directory as `*.e2e-spec.ts`
- Jest is configured separately for unit tests (root `package.json`) and e2e tests (`test/jest-e2e.json`)

## TypeScript Configuration

- Target: ES2023
- Module system: NodeNext (ESM-compatible)
- Decorators enabled: Required for NestJS decorators (`@Controller()`, `@Injectable()`, etc.)
- Strict null checks: Enabled
- Output directory: `dist/`

## Code Style

- Single quotes preferred (enforced by Prettier)
- Trailing commas required (enforced by Prettier)
- ESLint rules:
  - `@typescript-eslint/no-explicit-any`: Disabled
  - `@typescript-eslint/no-floating-promises`: Warning
  - `@typescript-eslint/no-unsafe-argument`: Warning

## NestJS Patterns

When adding new features:
1. Generate new resources using NestJS CLI: `nest generate <schematic> <name>`
   - Common schematics: `module`, `controller`, `service`, `provider`
2. Register new modules in `AppModule` imports array
3. Use constructor-based dependency injection for services
4. Apply decorators for routing (`@Get()`, `@Post()`, etc.) and validation
5. Keep controllers thin - delegate business logic to services
