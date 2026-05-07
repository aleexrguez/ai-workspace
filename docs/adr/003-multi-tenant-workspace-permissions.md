# ADR 003 — Multi-Tenant Workspace Permissions

## Status

Accepted

## Context

Multi-tenant SaaS requires strict data isolation. A cross-workspace data leak is a security incident, not a bug. The permission model must be defined before any feature work begins because it shapes every query, service method, and API endpoint.

## Decision

- **Workspace-based multi-tenancy:** Every scoped resource carries `workspaceId` as a required foreign key.
- **Role-based access** through a Membership join table with four roles: `owner`, `admin`, `member`, `viewer`.
- **Backend-enforced isolation:** Every workspace-scoped query and mutation validates membership in server-side code BEFORE accessing data. No exceptions.
- **Frontend permission checks are UX only.** They improve the user experience but are never the security boundary.
- **The AI/model layer never decides authorization.** Permissions are checked in the service layer before any AI call is made.
- **Cross-workspace denial must be tested explicitly.** Every workspace-scoped feature includes tests that verify a user from workspace A cannot access resources from workspace B.
- **Sensitive actions are logged** via AuditLog for traceability.

## Alternatives Considered

- **Row-level security (RLS) in Postgres:** Viable and provides defense-in-depth, but harder to test, debug, and reason about. Can be added later as a secondary layer without changing the application-level model.
- **Schema-per-tenant:** Overkill at this scale. Adds migration complexity and connection pooling challenges.
- **Clerk Organizations as sole permission source:** Too coupled to the auth provider. Insufficient for fine-grained document-level or conversation-level control that may be needed later.

## Consequences

- Every repository and service method that touches workspace data must accept and validate `workspaceId`. This adds boilerplate but makes the isolation boundary explicit and testable.
- The test suite must include cross-workspace denial cases for every workspace-scoped feature.
- The Membership table becomes a critical join in most workspace-scoped queries — needs proper indexing.
- Role definitions (what each role can do) must be documented and enforced consistently across all features.
