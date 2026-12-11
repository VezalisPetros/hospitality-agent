# System architecture v0.1 (proposed)

```mermaid
flowchart TD
  G[Guest web / QR / invitation] --> A[Backend API and identity]
  H[Host dashboard] --> A
  A --> O[Bounded agent orchestrator]
  O --> M[Model adapter]
  O --> T[Authorized tool gateway]
  T --> P[Policy and validation]
  P --> D[(PostgreSQL business state)]
  P --> R[Scoped hybrid retrieval]
  R --> D
  P --> S[Operational services]
  S --> D
  S --> V[Verify outcome]
  V --> O
  S --> Q[Durable approvals and notifications]
  Q --> D
  I[iCal / future PMS adapters] --> D
```

Cross-cutting: redacted traces, security, evaluation, rate limits and audit events. Every read and write is scoped before accessing data. The LLM is not the security authority. Actual flow can iterate rather than follow a fixed linear diagram.

## Component decisions
Modular monolith: one initial deployment with explicit identity, domain, retrieval, agent, integrations and observability modules. Easier transactions/debugging; split services only when measured need. Python/FastAPI/Pydantic proposed for AI ecosystem and typed contracts; React/TypeScript for mobile guest and host UI. PostgreSQL for integrity and transactions; pgvector to avoid separate vector service at small scale. Start raw model SDK and small controlled runtime; consider LangGraph/Temporal after understanding state/complexity. Docker and CI after runnable code; choose cloud later. No dependency versions yet.

## Trust boundaries
Internet clients -> authentication -> tenant/stay authorization -> scoped service APIs -> database. Model receives minimum required context; cannot issue raw SQL or access secrets. External integrations are untrusted and validated. Human approvals are exact, time-bound, and rechecked. Guest UI distinguishes proposed/pending/verified actions.

## Model choice
One tool-capable multilingual model initially. OpenAI Responses API is a proposed starting integration, not a binding choice. Earlier discussion used candidate model labels; verify actual current API model IDs, prices, capability and account access before recording them. Benchmark efficient and stronger models plus another provider where feasible. Model adapter isolates vendor-specific APIs; avoid prematurely abstracting every detail. No fine-tuning unless a measured behavioral gap warrants it.
