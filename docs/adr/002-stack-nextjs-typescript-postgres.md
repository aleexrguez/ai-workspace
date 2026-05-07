# ADR 002 — Stack: Next.js, TypeScript, Postgres

## Status

Accepted

## Decision

- **Next.js 16** (App Router) — full-stack React framework with RSC, server actions, and middleware.
- **React 19** — latest stable with concurrent features and server components.
- **TypeScript 5** — strict mode, type safety across full stack.
- **Postgres** — relational database with pgvector extension for future RAG.
- **Prisma** — type-safe ORM with migration tooling and auto-generated types.
- **Clerk** — managed authentication with multi-tenant support, webhooks, and organization features.
- **Tailwind CSS 4** — utility-first CSS framework.
- **shadcn/ui** (planned) — accessible component primitives built on Radix.
- **pnpm** — fast package manager with strict dependency resolution.
- **Zod** (planned) — runtime validation with schema-first types.
- **Vitest + Testing Library** (planned) — fast test runner compatible with TypeScript and React.
- **Inngest** (planned) — event-driven background jobs.
- **OpenAI API** (planned) — LLM primitives for chat and embeddings.

## Context

Need a full-stack framework with strong TypeScript support, SSR/RSC capability, and a mature ecosystem for building a multi-tenant SaaS product. The stack must support both traditional web features (auth, CRUD, permissions) and AI features (RAG, streaming, embeddings) without requiring a rewrite.

## Alternatives Considered

- **Drizzle** over Prisma: Lighter, closer to SQL, but less mature ecosystem and documentation. Prisma's auto-generated types and migration tooling are more proven for team productivity.
- **Auth.js** over Clerk: More DIY, requires more boilerplate for the workspace/organization model. Clerk provides this out of the box.
- **Supabase Auth** over Clerk: Couples authentication to the database provider. We want auth decoupled from data layer.
- **tRPC:** Adds complexity before the API surface stabilizes. Standard route handlers are sufficient for v1.

## Consequences

- Prisma generates types from the schema file, making it the single source of truth for the data model.
- Clerk handles auth complexity (sessions, webhooks, organizations) but introduces a vendor dependency.
- pnpm enforces strict hoisting, preventing phantom dependency issues.
- All planned tools are added incrementally — only when the first feature needs them.
