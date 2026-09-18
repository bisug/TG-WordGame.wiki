# ◈ Developer Guide

Welcome to the development side of WordSeek. This guide provides an overview of the project structure, technology choices, and how to contribute to the codebase.

---

### ◈ Project Structure
WordSeek is organized into a clean, modular structure:
- **`src/`**: Core source code.
  - **`commands/`**: Command handlers (e.g., `/new`, `/score`).
  - **`handlers/`**: Message, callback query, sync, tracking, and moderation handlers.
  - **`services/`**: Business logic (Game engine, user management).
  - **`queues/`**: Background jobs (BullMQ).
  - **`config/`**: Environment and constant configurations.
  - **`util/`**: Shared utilities (caching, guards, formatting, anticheat helpers).
- **`migrations/`**: Database schema migrations (Kysely).

---

### ◈ Tech Stack Rationale
▪ **Bun.js**: Chosen for its startup speed, native TypeScript execution, and built-in test runner.  
▪ **grammY**: The most modern and extensible Telegram framework, allowing for clean composer-based logic.  
▪ **Kysely**: Provides full type-safety for SQL queries, preventing runtime database errors.  
▪ **Valkey / Redis**: Cache, rate limiting, and BullMQ queues. The code speaks the Redis protocol and works with either.  

---

### ◈ Development Workflow

#### ▪ Local Setup
Follow the [Getting Started](Getting-Started) guide to set up your environment.
Use `bun run dev` to start the bot with hot-reloading.

#### ▪ Database Migrations
We use Kysely for migrations. To create a new migration:
```bash
bunx kysely-ctl migrate make my_migration_name
```
To apply migrations:
```bash
bun run db:migrate
```
After changing the schema, regenerate the typed database interfaces:
```bash
bun run db:codegen
```

#### ▪ Adding a Command
1. Create a new file in `src/commands/`.
2. Implement your logic using a `Composer`.
3. Export the composer and register it in `src/commands/index.ts`.

---

### ◈ Tooling & Quality Gates
| Command | Purpose |
| :--- | :--- |
| `bun run lint` | Biome formatting + lint check |
| `bun run typecheck` | Native TypeScript (`tsgo`) type check |
| `bun test` | Unit tests |
| `bun run build` | Production bundle check |
| `bun run format` | Auto-format with Biome |

Database-backed tests in `src/util/db-integration.test.ts` are skipped unless
`INTEGRATION_DB=1` is set. CI (`.github/workflows/ci.yml`) runs three jobs:
`build` (lint, typecheck, tests, bundle), `integration` (real Postgres +
Valkey/Redis services on the same pinned images as `docker-compose.yml`), and
`docker-build`. The CI Bun version comes from `.bun-version`.

### ◈ Contributing
We welcome contributions!
1. Fork the repository.
2. Create a feature branch.
3. Commit your changes with clear messages.
4. Open a Pull Request.

---
*Next: For common issues and solutions, see the [[FAQ & Troubleshooting]] guide.*
