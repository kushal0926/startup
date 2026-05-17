# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Package Manager
This project uses **pnpm** workspaces. Always use `pnpm` not `npm` or `yarn`.
When installing at the workspace root always add the `-w` flag.

## Project Structure
- `apps/web` - Next.js App Router frontend
- `apps/api` - Express REST API backend
- `packages/db` - Drizzle ORM schema and client
- `packages/auth` - Better Auth configuration
- `packages/models` - Shared TypeScript domain types
- `packages/typescript-config` - Shared tsconfig bases
- `packages/tooling` - Shared ESLint config

## Task Commands
- `task install` - Install all dependencies
- `task dev` - Start all apps in parallel
- `task build` - Build packages then apps
- `task lint` - Lint all packages
- `task type-check` - Type check all packages

## Key Rules
- NEVER use `any` type
- Always use `import type` for type-only imports
- Domain types go in `packages/models`
- Database schema changes require a new migration file
- Run `task type-check` after every significant change
- All packages use named exports, no default exports
  (except Next.js pages and config files which require them)