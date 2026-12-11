# Interview preparation

Answer from actual implementation and evidence, not aspirational claims.

| Question | Concepts to cover |
|---|---|
| Why this domain? | Real-world adoption hypothesis, clear tasks, integration limitations, pilot evidence |
| Why agent instead of chatbot? | Tool actions, state, verification; deterministic baseline |
| Why not multi-agent? | Coordination, cost, evaluation, failure surface |
| Why this model? | Actual model ID, fixed benchmark, Greek/English, safety, cost, latency |
| Why RAG vs fine-tuning? | Current property knowledge and provenance vs behavior adaptation |
| Why SQL and pgvector? | Exact facts, constraints, semantic search, alternatives |
| How prevent leakage? | Tenant/stay scope, RLS, tools, adversarial tests |
| How handle lost API response? | Idempotency, authoritative verification, retries |
| How resume approval days later? | Persisted state, event, scoped approval, revalidation |
| How evaluate an agent? | Final state, allowed actions, evidence, holdout, failures |
| How scale? | Measure bottlenecks, stateless APIs, queues, indexing, budgets |
| How onboard Airbnb guests? | Optional QR and stay link, iCal limits, authorized contact, PMS |
| How protect door codes? | Stronger verification, time scope, secret separation, rotation |
| What failed? | Actual experiments and trade-offs; no invented examples |

Practice whiteboard architecture, a 2-minute project pitch and a detailed failure story. Ask Codex to challenge assumptions and follow up on every claim.
