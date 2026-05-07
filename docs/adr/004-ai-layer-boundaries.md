# ADR 004 — AI Layer Boundaries

## Status

Accepted

## Context

AI behavior is probabilistic. Business logic is deterministic. Mixing them creates systems that are unpredictable, untestable, and insecure. The AI layer must be introduced gradually, with clear boundaries that keep deterministic logic in control.

## Decision

- **Strict separation:** Deterministic business logic (auth, permissions, validation, data access) lives in the service layer. Probabilistic AI behavior (completions, embeddings, RAG retrieval) lives in `server/ai/`.
- **AI output is untrusted.** All structured outputs are validated with Zod schemas before use in business logic.
- **Tool calls (future):** Permissions are checked in the service layer, not in prompts. Read tools and write tools are separated. Sensitive write operations require human approval.
- **Prompts must not contain secrets,** API keys, or PII beyond what the user explicitly provided in their message.
- **Cost tracking:** Every AI call is recorded as a UsageEvent with model, token counts, workspace, and user.
- **Prompt injection awareness:** RAG retrieval results and tool descriptions are injection surfaces. Defense relies on output validation and permission checks, not prompt-only guardrails.
- **AI traces and observability** (Langfuse/LangSmith, planned for v2) must not leak private user data unnecessarily.

## Alternatives Considered

- **LLM-as-orchestrator:** Let the agent decide everything including auth and data access. Dangerous — the model cannot be trusted with authorization decisions.
- **No structured output validation:** Faster to build but fragile. A single hallucinated field can corrupt downstream logic.
- **Defer cost tracking to later:** Leads to surprise bills and inability to attribute costs per workspace/user.

## Consequences

- More code per AI feature: validation layer, permission checks, and usage event recording are required for every AI interaction.
- The system remains auditable, testable, and secure regardless of model behavior.
- AI is a tool that the service layer calls, not a controller that orchestrates the application.
- Cost visibility is available from the first AI feature shipped.
