# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A monorepo demonstrating full-stack TypeScript development with Effect-TS. Contains four packages:

- `packages/client`: Vite + React frontend using TanStack Router
- `packages/server`: Node.js backend with Effect HTTP server
- `packages/domain`: Shared domain logic and RPC API definitions
- `packages/database`: PostgreSQL schema, migrations, and database client configuration

## Development Commands

### Environment Setup

This project uses Nix for reproducible development environments:

```bash
# Enter Nix shell (required before any commands)
nix shell -c $SHELL

# Install dependencies
pnpm install

# Start Jaeger for telemetry (requires Docker)
docker-compose up -d

# Copy environment variables
cp .env.example .env
```

### Running in Development

```bash
# Start client (runs on http://localhost:5173)
pnpm --filter client dev

# Start server (runs on http://localhost:3000)
pnpm --filter server dev
```

Run client and server in separate terminal windows, each in its own Nix shell.

### Building

```bash
# Build all packages (respects dependency order)
pnpm build

# Build specific package
pnpm --filter client build
pnpm --filter server build
pnpm --filter domain build
pnpm --filter database build
```

### Testing and Linting

```bash
# Run all checks (lint + typecheck + tests)
pnpm check:all

# Fast check (lint + typecheck, skips tests)
pnpm check:fast

# Run tests
pnpm test                # run once
pnpm test:watch          # watch mode
pnpm coverage            # with coverage

# Lint only
pnpm lint                # biome + eslint
pnpm lint:fix            # auto-fix issues

# Type check
pnpm check               # check root project references
pnpm check:recursive     # check all packages
```

### Database Operations

```bash
# Run migrations
pnpm --filter database migrate

# Reset database (drop all tables and re-run migrations)
pnpm --filter database reset
```

### Package Management

```bash
# Add dependency to specific package
pnpm add --filter client react-query
pnpm add -D --filter server @types/node

# Update Effect dependencies to latest versions
pnpm effect:list-latest  # check latest versions
pnpm effect:update-deps  # update to latest
```

## Architecture

### Effect-TS Patterns

This codebase heavily uses Effect-TS for functional programming:

- **Services**: Use `Effect.Service` for dependency injection (e.g., `ApiClient`, `StylesRepo`)
- **Layers**: Compose services with `Layer.provide` and `Layer.mergeAll`
- **Effects**: All async operations return `Effect<Success, Error, Requirements>`
- **Schema**: `@effect/schema` for runtime validation and type generation

### RPC Architecture

The RPC system connects client and server through shared domain definitions:

1. **Domain Package** (`packages/domain/src/`):
   - Define `HttpApiGroup` with endpoints (e.g., `StylesGroup`)
   - Define request/response schemas using `Schema.Class`
   - Define error types with `Schema.TaggedError`
   - Compose groups into `HttpApi` (e.g., `DomainApi`)

2. **Server** (`packages/server/src/`):
   - Implement handlers with `HttpApiBuilder.group`
   - Each handler receives typed `{ payload }` and returns `Effect`
   - Provide required services via `Layer.provide`
   - Services follow pattern: `Effect.Service` → `Effect.gen` → return API methods

3. **Client** (`packages/client/src/`):
   - Import `HttpApiClient.make(DomainApi)` to get typed client
   - Client methods automatically match server endpoints
   - Returns `Effect` with proper error types from domain

**Example Flow**:
```typescript
// 1. Domain: Define API (packages/domain/src/styles-rpc.ts)
export class StylesGroup extends HttpApiGroup.make("styles")
  .add(HttpApiEndpoint.get("list", "/").addSuccess(Schema.Array(Style)))
  .prefix("/styles") {}

// 2. Server: Implement (packages/server/src/domain/styles/styles-rpc-live.ts)
export const StylesRpcLive = HttpApiBuilder.group(DomainApi, "styles", (handlers) =>
  Effect.gen(function* () {
    const repo = yield* StylesRepo;
    return handlers.handle("list", () => repo.findAll());
  })
);

// 3. Client: Call (packages/client/src/)
const client = yield* HttpApiClient.make(DomainApi);
const styles = yield* client.styles.list();
```

### Client State Management

Uses `@effect-atom/atom-react` for Effect-based state management:

- Create atoms with `Atom.of` or `Atom.make`
- Use `useAtom` hook for reactive state in components
- `makeAtomRuntime` creates runtime with global layers (logger, services)
- Mount runtime with `useAtomMount` in root component

### Database Access

Uses `@effect/sql` with PostgreSQL:

- `SqlSchema.findAll`, `SqlSchema.single` for queries with automatic Schema validation
- `sql` tagged template for raw queries with automatic camelCase/snake_case conversion
- `sql.insert(obj)` and `sql.update(obj)` for parameterized inserts/updates
- Services extend `Effect.Service` and use `SqlClient.SqlClient` from context
- See `pgConfig` in `packages/database/src/database.ts` for type configurations

### TypeScript Project References

Uses TypeScript project references for fast incremental builds:

- Root `tsconfig.json` references all packages
- Each package has `tsconfig.json` (dev) and `tsconfig.build.json` (production)
- Build with `tsc -b` for incremental compilation
- Domain must build before client/server (dependency order handled by pnpm)

## Common Patterns

### Adding a New RPC Endpoint

1. Define endpoint in `packages/domain/src/{feature}-rpc.ts`:
   - Create request/response schemas
   - Add to `HttpApiGroup` with appropriate HTTP method
   - Export error types if needed

2. Implement handler in `packages/server/src/domain/{feature}/{feature}-rpc-live.ts`:
   - Use `HttpApiBuilder.group` to implement handlers
   - Create service if complex logic needed
   - Provide service layer to handler

3. Add route to server in `packages/server/src/server.ts`:
   - Add new group to `DomainApi` in domain package
   - Server automatically picks up new endpoints

4. Use in client:
   - Import `ApiClient` service
   - Call `client.http.{group}.{endpoint}()`

### Creating a New Service

```typescript
// packages/server/src/domain/{feature}/services/{service-name}.ts
export class MyService extends Effect.Service<MyService>()("MyService", {
  dependencies: [/* Layer dependencies */],
  effect: Effect.gen(function* () {
    // Get dependencies
    const dep = yield* SomeDependency;

    // Return public API
    return {
      myMethod: (input: Input) => Effect.gen(function* () {
        // Implementation
      })
    } as const;
  })
}) {}
```

### Database Migrations

1. Create migration file in `packages/database/src/migrations/`:
   - Format: `XXXX_description.ts`
   - Export `migration` object with `name` and `migration` function

2. Migration receives `sql` client for executing queries

3. Run with `pnpm --filter database migrate`

## Environment Variables

Required environment variables (see `.env.example`):

- `VITE_ENV`: Environment name (local/dev/staging/prod) for client
- `VITE_API_URL`: Backend API URL for client
- `ENV`: Environment name for server
- `DATABASE_URL`: PostgreSQL connection string
- `OTLP_URL`: OpenTelemetry collector URL for traces (Jaeger)

## Testing

- Uses Vitest for all packages
- Place tests next to source files with `.test.ts` suffix
- Effect provides `@effect/vitest` for testing Effect code
- Server uses `@testcontainers/postgresql` for integration tests

## Package Versions

All Effect packages are pinned to specific versions in root `package.json` `pnpm.overrides` to ensure compatibility across the monorepo.
