# AI Workspace

Production-grade AI SaaS for document knowledge work and controlled automations.

## Stack

Next.js 16 / React 19 / TypeScript 5 / Tailwind CSS 4 / Prisma / Postgres / Clerk / pnpm

## v1 Scope

Login, workspaces, backend workspace permissions, document upload, basic parsing, RAG with citations, streaming chat, conversation history.

## Prerequisites

- Node.js 20+
- pnpm 9+
- Docker (for Postgres)

## Getting Started

```bash
pnpm install
cp .env.example .env.local
docker compose up -d
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Project Structure (target)

```
src/
  app/           # Next.js App Router — thin route handlers only
  features/      # Self-contained domain features
  server/        # Backend-only: db, auth, permissions, services
  shared/        # Reusable components, hooks, schemas, utils
  lib/           # Framework/library configuration
```

Directories are created as needed when the first code requires them.

## Architecture Decisions

See [docs/adr/](docs/adr/) for recorded architecture decisions.

## Development

```bash
pnpm dev    # Start dev server
pnpm build  # Production build
pnpm lint   # Run ESLint
```
