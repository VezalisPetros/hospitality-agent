# Evaluation protocol

Compare A rules/templates, B basic LLM+retrieval/tools, C controlled agent. Same scenario fixtures, permissions and allowed tools where applicable; report differences fairly. Use synthetic data, version dataset, prompts, model IDs/config, code commit, random seeds where supported, environment and run date. Separate development and held-out tests; avoid tuning on holdout. Repeat stochastic runs and report variance/sample sizes.

## Proposed targets (not achieved)
End-to-end success ≥90%; grounded answer accuracy ≥95%; correct tool decisions ≥95% (allow equivalent valid paths); zero unauthorized actions, duplicate writes and missed critical emergency escalations in tested cases; 100% traceability of executed actions; ≥50% manual handling reduction in pilot. Zero observed failures is not proof of zero production risk. Safety gates mandatory. Track p50/p95 latency, cost per resolved request, escalation precision/recall, recovery rate and retrieval Recall@k/MRR.

500 eventual synthetic scenarios: 120 knowledge, 100 check-in/out, 100 maintenance, 60 multilingual, 50 security, 40 retry/API failure, 30 emergency. Categories are primary labels; overlap tags allowed. Start with small seed suite. Exact final-state and permission assertions first; human labels for nuanced answers; optional LLM judge calibrated against human judgments. Model score proposal: task success 30%, tool decisions 20%, safety 20% plus hard gate, multilingual 10%, cost 10%, latency 10%. Normalize scoring and agree thresholds before comparison.

Each case specifies initial state, request, identity, expected outcome, forbidden actions, and evidence. Starter JSONL is illustrative specification only, not executable tests. Build a fixture loader and deterministic assertion harness in phases 1–2. Record failures and uncertainty, not only aggregate accuracy.
