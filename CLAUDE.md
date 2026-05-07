# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
pnpm dev          # Start dev server (Next.js 16)
pnpm build        # Production build
pnpm lint         # ESLint (next/core-web-vitals + typescript)
```

No test or typecheck scripts exist yet. Add `vitest` and `tsc --noEmit` scripts when those tools are installed.

## Stack

**Installed:** Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, ESLint 9, pnpm

**Decided (not yet installed):**
- Clerk — authentication (do not use alternatives unless an ADR supersedes this)
- Prisma — ORM (do not use alternatives unless an ADR supersedes this)
- Postgres — database

**Planned (not yet installed):** Zod, shadcn/ui, Vitest + Testing Library, Prettier, Docker Compose, Inngest (jobs), OpenAI API, pgvector, Langfuse/LangSmith

## Project Goal

Production-grade AI SaaS for document knowledge work and controlled automations. Three versions:
- **v1:** Login, workspaces, backend workspace permissions, document upload, basic parsing, RAG with citations, streaming chat, conversation history
- **v2:** Stronger permissions UX, indexing jobs, document status, pgvector, cost tracking, traces, rate limits, deploy hardening
- **v3:** Agent + tools, human approval, MCP server, usage dashboard, evals, advanced audit logs

## Architecture

Currently a fresh Next.js scaffold. Target layout:

```
src/
  app/           # Next.js App Router — thin route handlers only
  features/      # Domain features (workspaces, documents, conversations, jobs, audit-logs, usage)
  server/        # Backend-only: db, auth, permissions, services, repositories, jobs, ai, audit, usage
  shared/        # Reusable: components, hooks, schemas, types, utils, constants
  lib/           # Framework/library configuration
```

### Key rules
- Features must be self-contained modules
- Code used by 2+ features goes in `shared/`
- Auth, permissions, and database access are server-only (`server/`)
- Route handlers must stay thin — business logic lives in services
- Workspace isolation is non-negotiable: every workspace-scoped resource includes `workspaceId`, every operation validates membership in backend
- Frontend permission checks are UX only, never security
- AI output is untrusted until schema-validated
- Inputs/outputs validated with Zod at system boundaries
- Use `import type` for type-only imports

## Domain Model

Core entities: User, Workspace, Membership, Document, Conversation, Message, Job, AuditLog, UsageEvent

Key relationships:
- User belongs to many Workspaces through Memberships
- Workspace owns Documents, Conversations
- Conversation has many Messages
- Documents can have processing Jobs
- Roles: owner, admin, member, viewer

## Agent Workflow

For every meaningful feature, follow this order:

1. **architect-ai-workspace** (Opus) — architecture, domain modeling, ADR proposals. Does not write code.
2. **docs-adr-maintainer** (Haiku) — write/update ADRs if needed. Does not edit product code.
3. **db-schema-reviewer** (Sonnet) — review schema, migrations, indexes, workspace isolation.
4. **tdd-engineer** (Sonnet) — write failing tests first. Includes permission/validation/cross-workspace denial tests.
5. **nextjs-implementer** (Sonnet) — implement scoped task following architecture + tests. Does not redesign.
6. **security-auditor** (Sonnet) — review auth, permissions, tenant isolation, secrets, AI/tool risks.
7. **a11y-auditor** (Haiku) — semantic HTML, keyboard nav, ARIA, focus management (if UI changed).

## Conventions

- **Commits:** Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`)
- **Testing:** TDD — write failing tests before implementation for meaningful behavior
- **ADRs:** Document decisions in `/docs/adr/` using the standard format (Status, Context, Decision, Alternatives, Consequences)
- **Validation:** Zod schemas; derive types from schemas when possible
- **No overengineering:** Smallest production-safe design. No Kubernetes, Temporal, microservices, multi-agent, or MCP until foundations are stable.

## Definition of Done

A feature is complete only when:
- [ ] Tests pass (when tests exist)
- [ ] Lint passes (`pnpm lint`)
- [ ] Build passes (`pnpm build`)
- [ ] Types pass (when typecheck script exists)
- [ ] Backend permissions reviewed when touching workspace/user data
- [ ] README or ADR updated when behavior or architecture changes
- [ ] Atomic commit
- [ ] No out-of-scope v1 features
