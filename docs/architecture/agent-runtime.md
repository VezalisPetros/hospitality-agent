# Controlled agent runtime

Use a single LLM for language interpretation and tool selection; deterministic services enforce permissions, scheduling and writes. Compare rules-only, simple LLM+tools/RAG and controlled orchestration. Multi-agent complexity is deferred until evidence.

## Tools (proposed contracts)
Read: get_property_details, get_reservation, search_property_knowledge, get_cleaning_schedule, check_checkout_availability, get_maintenance_status, verify_task_status. Write: create_maintenance_task, request_host_approval, update_checkout_time (internal only, restricted), notify_host. Scope derived from server session, not model arguments. Validate schemas and semantic constraints; return typed success/failure, provenance and freshness. No arbitrary SQL or network tools.

## State machine
RECEIVED -> INVESTIGATING -> PROPOSED -> AWAITING_GUEST / AWAITING_HOST -> AUTHORIZED -> EXECUTING -> VERIFYING -> COMPLETED. Alternate terminal states: REJECTED, ESCALATED, FAILED, CANCELLED. Resume from persisted state on event; do not hold LLM connection open. Approval binds action parameters, actor, expiry and state version. Recheck business state after approval. Distinguish internal change from external booking change.

## Reliability
Bound iterations, tokens, time and tool calls; classify retryable failures; use stable operation idempotency key and unique constraint; query authoritative outcome if response lost. Use transactions, optimistic concurrency or locks as appropriate; test duplicate requests and crashes. Durable notification outbox when needed; do not claim delivery without evidence. Circuit breakers and queues only as justified.

## Observability
Trace IDs, model/prompt versions, tool name, redacted arguments, retrieval IDs, policy result, duration, cost, error, final state. Do not store private chain of thought or secrets. Store concise observable decision rationale. Provide host escalation and operational audit separate from debugging logs.
