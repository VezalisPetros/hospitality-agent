# Learning curriculum

Use ROADMAP phases in order, while introducing tests/security as soon as relevant. For each topic explain fundamentals, diagram execution, compare alternatives, predict outcome, run an experiment, inspect the generated code, explain back.

| Topic | What the owner should explain |
|---|---|
| APIs and persistence | HTTP contracts, Pydantic, transactions, indexes, migrations, auth |
| LLM fundamentals | tokens, inference, sampling, context limits, structured output, provider trade-offs |
| Retrieval | embeddings, similarity, lexical/hybrid, chunking, ranking, multilingual evaluation |
| Agents | function schemas, tool loop, state machines, orchestration, bounded autonomy |
| Context | memory vs business truth, summaries, context budgets, source provenance |
| Reliability | retries, idempotency, concurrency, durable execution, verification |
| Security | injection, authorization, tenant isolation, secrets, privacy |
| Evals | gold labels, state assertions, metrics, holdout, ablations, variance, judge calibration |
| Production | CI, Docker, deployment, observability, cost, incident response |
| Advanced | MCP, voice streaming, vision, routing, fine-tuning only when warranted |

Owner need not type implementation but should read critical code and explain it. Codex should not move to next milestone until understanding and approval.
