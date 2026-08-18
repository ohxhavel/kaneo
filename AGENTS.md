# Kaneo agent guide

Kaneo is a fast, deliberately simple, self-hosted project-management platform. The Hono API owns domain behavior and authorization, the React app consumes its typed client, PostgreSQL stores durable state, and events plus WebSockets keep clients current. Redis is optional and coordinates realtime delivery across multiple API instances.

This is an operating guide, not a README. These rules are good defaults; explicit developer and user instructions take precedence.

## Principles

- Simplicity is a product requirement. Build the smallest model that makes correct behavior obvious.
- Features should solve a real problem without making routine work heavier.
- Protect performance, especially on task-heavy boards and realtime views.
- Keep self-hosting straightforward and single-instance deployments first-class. Do not make Redis or another managed service mandatory without an explicit product decision.
- Support both bundled same-origin deployments and separately hosted API and web deployments.
- Protect user data, workspace boundaries, and authorization checks.
- Read the relevant implementation before changing it. Follow an established local pattern when it fits, but do not preserve accidental complexity merely because it exists.
- Stay focused. Do not mix requested work with speculative features, broad refactors, or unrelated cleanup.

## Architecture

pnpm workspace (`packages/**`, `apps/**`) orchestrated by Turborepo.

- `apps/api` — Hono API (`@kaneo/api`, port 1337): Better Auth, Drizzle/PostgreSQL access, events, WebSockets, scheduler, integrations, billing, storage, and MCP HTTP routes.
- `apps/web` — React/Vite UI (`@kaneo/web`, port 5173): TanStack Router and Query, fetchers, hooks, realtime cache updates.
- `apps/docs` — Mintlify product and API documentation content (`docs.json` plus `.mdx`); no build script of its own.
- `apps/site` — public Next.js site (`@kaneo/site`, port 3001).
- `packages/libs` — shared typed Hono client (`client`, `windowId`) and API URL resolution.
- `packages/permissions` — canonical permission vocabulary and built-in roles.
- `packages/mcp` — published stdio MCP package.
- `packages/email` — React Email templates and SMTP configuration; preview server on port 3002.
- `packages/planka-import` — published Planka migration CLI.
- `packages/typescript-config` — shared tsconfig bases.
- `i18n/` — locale JSON plus `resources.ts`; `scripts/i18n/` holds the parity tooling.
- `tests/api` — API unit tests; `tests/api-integration` — PostgreSQL-backed integration tests (see its `README.md`).
- `charts/kaneo` — Helm surface. `Dockerfile.kaneo` plus `deploy/kaneo-entrypoint.sh` build the bundled single-container image; `compose.yml` runs the published image and `compose.local.yml` builds locally.
- `.agents/skills` — vendored third-party skills pinned in `skills-lock.json`, surfaced through the `skills/` and `.claude/skills/` symlinks. `.claude/skills/verify` is this repo's own end-to-end verification recipe.
- `plans/` — completed motion/animation work plans, including vetted non-findings worth not "fixing" again.

### Where API behavior lives

Each domain owns a directory under `apps/api/src/` with a Hono router in `index.ts` and one file per operation in `controllers/` — `task`, `project`, `column`, `comment`, `label`, `activity`, `workspace`, `user`, `invitation`, `notification`, `notification-preferences`, `time-entry`, `task-relation`, `external-link`, `search`, `workflow-rule`, `instance`, `config`, `billing`, `oauth`.

Cross-cutting subsystems: `database/` (schema, relations, connection resolution, startup preparation), `events/`, `ws/` (broadcast adapter with in-memory and Redis implementations), `redis/`, `scheduler/` (due-date and trial reminders, seat reconciliation, project webhook reminders), `storage/` (S3), `mcp/` (HTTP transport plus OAuth store), `plugins/` (Discord, Slack, Telegram, GitHub, Gitea, generic webhook — config, client, and events per plugin, registered through `plugins/registry.ts`), the `*-integration/` routers that expose them, `migrations/` and `utils/migrate-*.ts` (data backfills that run at startup), and `utils/` (permission middleware, API-key verification, OpenAPI spec normalization).

## Boundaries that must hold

- The API is the authority for authentication and authorization. Hiding an action in the UI is not an authorization check.
- Workspace-scoped operations must use the existing `@kaneo/permissions` vocabulary and API middleware.
- Do not expose secrets, credentials, internal fields, or private workspace data through responses, logs, events, WebSockets, or MCP tools.
- Public API behavior must retain accurate Valibot validation and OpenAPI metadata.
- Mutations that affect realtime state must consider event publication, WebSocket delivery, and client cache invalidation.
- Database changes must work for existing installations, not only empty development databases.
- User-facing web copy must use static i18n keys. `i18n/en-US.json` is the source of truth.
- Paid-tier behavior belongs behind the existing entitlement middleware, not ad-hoc plan checks. Cloud-only abuse gates stay off unless `KANEO_CLOUD` is set.
- Asset and upload routes must keep authorizing access per object; do not widen `storage/` reads or inline content types casually.
- Outbound destinations for webhooks and notification receivers stay SSRF-guarded; private addresses require the explicit opt-in.

## Follow a change through

Before calling a behavior change complete, decide which surfaces apply:

- API route, validator, controller, authorization, error behavior, and OpenAPI description.
- Typed client, web fetcher, query or mutation hook, cache invalidation, and UI states.
- Events, project- or user-scoped WebSockets, and optional Redis fan-out.
- Permission definitions, API enforcement, and UI capability checks.
- MCP, API keys, webhooks, and relevant external integrations.
- Schema, relations, generated migration, indexes, cascades, and existing data.
- Translations, accessibility, user documentation, Docker, and Helm.
- Reverse states: create/delete, assign/unassign, enable/disable, connect/disconnect, and a visible current state.

Not every change touches every surface. Make the decision deliberately rather than expanding scope automatically.

## Project conventions

- Keep API handlers thin and domain behavior in controllers or focused utilities. New operations follow the `domain/index.ts` route plus `domain/controllers/<verb-noun>.ts` layout.
- Validate API inputs with Valibot unless an existing integration requires another library. Use `HTTPException` for expected HTTP failures.
- Use `requireWorkspacePermission` rather than duplicating role checks.
- Use `publishEvent()` when a mutation drives activity, notifications, integrations, or realtime updates.
- Keep web requests in `apps/web/src/fetchers/<domain>/` and server state in the TanStack Query hooks under `apps/web/src/hooks/queries/` and `hooks/mutations/`.
- Use the client from `@kaneo/libs`; do not create a parallel untyped request layer.
- Define database schema in `apps/api/src/database/schema.ts` and relations in `apps/api/src/database/relations.ts`.
- Generate migrations with `pnpm --filter @kaneo/api db:generate`, inspect the SQL in `apps/api/drizzle/`, and include it with the schema change.
- Prefer inferred TypeScript types and `type` over `interface` unless extension or declaration merging is required.
- Comments should explain constraints or surprising decisions, not narrate code.
- Sentry is opt-in through `apps/api/src/instrument.ts` and `apps/web/src/instrument.ts`; with no DSN configured the SDK never initializes, and it must stay that way.

## Commands

- Install: `pnpm install`. Requires pnpm 10.32.1 and Node.js 20.19 or newer (CI uses 20.20.2).
- `pnpm dev` runs every package that defines a dev script (API on 1337, web on 5173, site on 3001, email preview on 3002, MCP watch). Narrow it with `pnpm --filter @kaneo/api dev` or `pnpm --filter @kaneo/web dev`.
- `pnpm build`, `pnpm typecheck`, `pnpm test`, `pnpm test:integration` run the Turbo pipelines. `pnpm exec biome ci .` is the read-only lint that CI enforces.
- API tests live under `tests/` but run through `apps/api`'s vitest configs: `pnpm --filter @kaneo/api test:unit` covers `tests/api/**`, and `test:integration` covers `tests/api-integration/**` serially with a single worker and a mocked `@kaneo/email`. Web and package tests are colocated `*.test.ts(x)` files.
- Narrow a run with a name filter, for example `pnpm --filter @kaneo/api exec vitest run --config vitest.config.ts publish-event`.
- Integration tests need a reachable PostgreSQL and `DATABASE_URL`; CI provisions `postgres:16`.
- Database: `db:generate`, `db:migrate`, `db:studio`, `db:seed:user-data` on `@kaneo/api`. Migrations also run automatically at API startup, and a failing migration exits the process.
- `pnpm --filter @kaneo/api openapi:export` regenerates the OpenAPI document.
- `pnpm i18n:check` verifies locale parity against `en-US` (`--fix` fills gaps); `pnpm i18n:report` and `pnpm i18n:schema` cover coverage reporting and schema regeneration. These are not gated in CI, so run them yourself when touching keys.
- CI (`.github/workflows/ci.yml`) runs Biome, typecheck, unit tests, build, integration tests, and a `Dockerfile.kaneo` smoke build; the nightly workflow repeats them and publishes images.

## Safety and tooling

- Server environment variables come from the root `.env`; local Vite-only overrides belong in `apps/web/.env.local`. See `ENVIRONMENT_SETUP.md`.
- Never use production databases, storage, or credentials for development or tests.
- Preserve unrelated work in a dirty worktree. Do not delete data or generated files unless the task requires it and the target is verified.
- Track processes you start and stop only those processes; never kill by broad name or path patterns.
- The root and package `lint` scripts run Biome with `--write` and can modify unrelated files. Prefer targeted checks while iterating and inspect formatter changes.
- Commits follow Conventional Commits (commitlint). The pre-commit hook runs `biome ci .` and a full `pnpm run build`, so committing is slow and fails on any type or build error anywhere in the workspace.
- Do not commit, push, or open a pull request unless explicitly requested.

## Verification

Use the smallest proof that covers the changed behavior, then broaden it when the blast radius requires it.

- Utility or UI logic: focused unit/component tests and the affected package typecheck.
- API behavior: focused API tests; use integration tests when routing, authentication, authorization, or PostgreSQL behavior matters.
- Database changes: relevant integration tests and migration inspection.
- Cross-package contracts: typecheck or build all affected consumers.
- Realtime changes: verify the event-to-WebSocket-to-cache path and consider both in-memory and Redis delivery.
- Deployment changes: validate the affected Docker, Helm, or startup path.
- User-visible flows: use a real browser pass when requested or when it is the only meaningful proof. The `verify` skill holds the launch, database-inspection, and UI-driving recipe.

Run repository-wide checks when a change crosses packages broadly, before a requested commit or pull request, or when explicitly asked. Report what ran and what did not.

## Glossary

- **instance**: one deployed Kaneo installation.
- **workspace**: the top-level collaboration and authorization boundary.
- **project**: a task container inside a workspace.
- **role**: a workspace-scoped set of permission statements.
- **activity**: durable, user-visible history.
- **event**: an internal notification used by activity, integrations, notifications, or realtime updates.
- **plugin**: an event-driven outbound integration under `apps/api/src/plugins/`, configured per workspace or project.
- **entitlement**: a billing-derived capability gate enforced by API middleware.

Update this guide only for recurring, observed failure modes. Put narrow workflows in skills or dedicated documentation.
