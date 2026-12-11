# Roadmap

All phases below are planned, not complete. Security, testing and documentation start with the first code, rather than being deferred to a late phase.

| Phase | Learning focus | Deliverable / exit gate |
|---|---|---|
| 0 | Requirements, hospitality domain, ADRs, repo setup | Owner agrees scope, risks, initial schema and milestone acceptance criteria |
| 1 | Python, FastAPI, SQL, transactions, test fixtures | Synthetic properties, stays and tasks; authorized CRUD and deterministic tests |
| 2 | Business rules, scheduling, baseline | Rule-based knowledge/check-in/maintenance flows; reference final-state tests |
| 3 | LLM APIs, tokens, structured outputs, prompting | One verified model integration with mocked tests, intent handling and measured baseline |
| 4 | Embeddings, chunking, retrieval, multilingual evaluation | Compare lexical, semantic and hybrid retrieval against labeled evidence |
| 5 | Tool calling, agent loops, orchestration | Bounded agent resolves three workflows using authorized tools |
| 6 | Context, memory, durable workflows | Resume approval across restarts; cancellation and stale-data tests |
| 7 | Security, resilience, observability | Tenant isolation, access controls, idempotency, redacted tracing, adversarial tests |
| 8 | Model evaluation, ablation, optimization | Reproducible benchmark report vs simpler baselines; model choice recorded |
| 9 | Deployment and pilot readiness | Secure host/guest UI, QR/invitations, monitored supervised pilot if authorized |
| 10 | Advanced extensions | Voice, vision, MCP, PMS, routing or fine-tuning only with a justified need |

Discovery runs in parallel from Phase 0. Build vertical slices; minimal host/guest UI can appear early to support demos. Design iCal ingestion and invitations early, implement before pilot. Do not wait until Phase 7 to enforce authorization.

## Current milestone
Phase 0 — starter documents prepared; owner review and technical implementation not started.
