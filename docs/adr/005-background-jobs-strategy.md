# ADR 005 — Background Jobs Strategy

## Status

Accepted

## Context

Document processing (parsing, chunking, embedding generation) and workspace indexing are long-running operations that must not block HTTP request/response cycles. The system needs reliable asynchronous job execution with retries, observability, and failure handling.

## Decision

- **Inngest** for background jobs: event-driven architecture, serverless-compatible, built-in retries and step functions, local dev server, native Next.js integration.
- **No long-running jobs inside HTTP request handlers.** All heavy work is delegated to Inngest functions.
- **Initial job types:** document parsing, chunk embedding, workspace indexing.
- **Jobs are workspace-scoped:** Every job carries `workspaceId` and is tracked via the Job entity with status progression (`pending` → `running` → `completed` | `failed`).

## Alternatives Considered

- **Temporal:** Powerful workflow engine with durable execution, but heavy operational burden (requires a Temporal server). Overkill for v1 scope.
- **BullMQ:** Requires Redis infrastructure and more DIY work for retries, observability, and dashboards.
- **Next.js `after()` / background functions:** Limited durability guarantees. No built-in retry mechanism. Not suitable for operations that take minutes.
- **pg-boss:** Postgres-backed job queue. Viable and avoids new infrastructure, but smaller ecosystem and less tooling for Next.js compared to Inngest.

## Consequences

- Inngest introduces a vendor dependency but dramatically reduces infrastructure complexity compared to self-hosted alternatives.
- Local development uses the Inngest dev server for testing and debugging jobs.
- Job functions are plain TypeScript with clear input/output boundaries, making migration to BullMQ or pg-boss feasible if Inngest becomes unsuitable.
- The Job entity in the database provides application-level tracking independent of Inngest's internal state.
