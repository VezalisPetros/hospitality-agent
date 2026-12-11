# Requirements and acceptance criteria

| ID | Requirement | Acceptance example |
|---|---|---|
| R01 | Host can configure multiple properties | Host A cannot view Host B records |
| R02 | Permanent property QR opens public concierge | No guest account; no sensitive data exposed |
| R03 | Expiring reservation invitation supports pre-arrival | Valid token creates scoped session; cancelled stay revokes access |
| R04 | Answer Greek/English property questions | Grounded answer with source ID; missing info escalates |
| R05 | Check early/late checkout | Exact time constraints checked; proposal is not a confirmed change |
| R06 | Maintenance request | One ticket on repeated request; verified ticket ID and state |
| R07 | Host approvals | Pending state survives restart; stale approval revalidated |
| R08 | Calendar import | Busy events imported, marked stale when outdated; no identity inferred |
| R09 | Secure arrival page | Verified guest, active access window and host release required; no secrets to LLM |
| R10 | Guest notifications | Permitted channel, deduplication, accurate delivery state; failure visible |
| R11 | Observability | Redacted trace links tool execution, decision and outcome |
| R12 | Emergency escalation | Safety-first response and urgent human escalation; no guarantee of emergency monitoring |
| R13 | Guest lifecycle | Revoke sensitive access after checkout/cancellation; retention policy applied |

## Inputs
Guest messages; host-provided property facts, rules, manuals; confirmed reservations; calendars and cleaning schedules; maintenance records; conversation history; approvals. Future images and audio.

## Outputs
Grounded guest responses, clarifying questions, task records, approval requests, verified internal schedule updates, escalation status, audit events and analytics. No claim that an Airbnb booking was changed unless an authorized integration independently verifies it.

## Non-functional requirements
Accuracy, tenant isolation, least privilege, bounded latency/cost, availability, auditability, data minimization, accessible mobile UI, Greek/English usability. Set concrete latency and uptime objectives after baseline measurements.

## Authority
Structured confirmed reservation and policy records override conversational claims. iCal is availability evidence only. Conflicting or stale records require clarification or human review. Human approval is scoped to an exact action and must be revalidated before execution.
