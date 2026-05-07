# ADR 001 — Product Scope: AI Workspace

## Status

Accepted

## Context

We need a clear product scope to prevent scope creep and guide incremental delivery. This is production software — not a demo, tutorial, or toy chatbot. Without explicit versioning boundaries, there is a risk of building v3 features before v1 foundations are solid.

## Decision

Three-phase versioning strategy:

- **v1:** Login, workspaces, backend workspace permissions, document upload, basic parsing, RAG with citations, streaming chat, conversation history.
- **v2:** Stronger permissions UX, indexing jobs, document status, pgvector optimization, cost tracking, traces, rate limits, deploy hardening.
- **v3:** Agent + tools, human approval, MCP server, usage dashboard, evals, advanced audit logs.

Explicitly excluded from all versions: payments, Kubernetes, Temporal, microservices, fine-tuning, multi-agent systems.

## Alternatives Considered

- **Single monolithic release:** Ship everything at once. Too risky — delays feedback, increases blast radius of failures.
- **Microservice per feature from the start:** Overengineering. Adds infrastructure complexity before product-market fit.
- **Demo-first approach:** Build a quick prototype and iterate. Wrong quality target — this project prioritizes production-readiness from v1.

## Consequences

- Each version builds on the previous. v1 must be solid before v2 work begins.
- Scope for each version is closed once development starts. New ideas go into the next version.
- Backend workspace permission validation is mandatory from v1, not deferred to v2.
- Features not listed in v1 scope must be explicitly rejected during v1 development.
