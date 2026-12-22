# AGENTS.md

NestJS 12 boilerplate: TypeORM 1 on PostgreSQL, JWT auth, organizations, Vitest. Scripts are in `package.json`.

Before you push, run `npm run lint:check`, `npm run format:check`, `npm run build` and `npm test`. Run `npm run test:e2e` too when you touch persistence or HTTP behavior; it needs Postgres and JWT keys (`npm run keys:generate`).

- App code is CommonJS; the `@nestjs/*` packages are ESM and load through `require(esm)`. Use relative imports only, no `src/*` alias.
- Register entities in `src/config/database.ts` as classes, not globs. Globs load a second copy of each class under the test runner and the CLI, and TypeORM then cannot find metadata.
- Every request body has a class-validator DTO. The global `ValidationPipe` rejects unknown fields.
- Scope tenant data with `OrganizationGuard` and `@CurrentMembership()` (see `src/tasks/`). No `X-Organization-Id` header means personal scope; a caller who is not a member gets 404, not 403.
- Never log secrets, tokens or password hashes, and never return `password` from an endpoint.
- Configuration comes from environment variables only. Add each new one to `.env.example`.
- `npm run schema:sync` is for development only. Ship schema changes as migrations.
- Conventional Commits, one focused change per pull request.
