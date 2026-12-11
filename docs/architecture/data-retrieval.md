# Data, retrieval and context

## Logical entities
Organizations, users/memberships, properties, guests (minimal), reservations, calendar sources/events, cleaning tasks, policies, documents/versions/chunks, conversations/messages, workflow runs, tool calls, approvals, maintenance tickets, notifications, audit events, invitation sessions. Each protected entity has explicit tenant scope; enforce composite relationships and test row-level security. Use UTC timestamps and property timezone for scheduling; use transactions and constraints for conflicts/idempotency.

Business facts: relational SQL queries through narrow services. Documents: raw file storage (local synthetic initially, object storage when needed), metadata and versioned chunks; never embed access credentials. Runtime state: persisted records, not only model history. Retention and deletion scoped by tenant; avoid real data in local development.

## Retrieval experiments
Begin with curated property facts and full-text search. Compare semantic search with multilingual embeddings, then hybrid ranking (e.g. reciprocal rank fusion). Filter by tenant, property, audience and current document version before returning candidates. Compare section-aware vs fixed chunking, optional reranking/query rewriting/context compression only if evidence supports. Measure Recall@k, MRR, grounded answer accuracy, latency and cost with Greek/English queries including exact appliance codes. Evaluate Greek lexical tokenization rather than assuming default English settings work.

## Context construction
System instructions, authorized property/stay scope, relevant policies, recent messages, optional summary, retrieved evidence with source IDs, tool schemas, workflow state, current message. Budget tokens; keep authoritative business facts fresh. Summaries are fallible, not permission or truth. Separate conversation memory from durable workflow state. Missing evidence => clarify/escalate.

## Data ingestion
Validate types/size; parse and normalize; preserve sections; assign document/version and audience metadata; embed; index; retire old version atomically. Treat document content as untrusted; reject secrets from knowledge ingestion. Start with synthetic data, then authorized de-identified data only after review.
