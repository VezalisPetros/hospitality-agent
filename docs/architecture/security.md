# Security and privacy threat model

| Threat | Control | Test |
|---|---|---|
| Cross-tenant read/write | server-derived scope, DB policies, role checks | malicious IDs, direct service calls |
| Prompt injection | untrusted context, narrow tools, deterministic authorization | guest/document override attempts |
| Leaked invitation | hashed high-entropy token, expiry/revocation, secure exchange | expired/replayed/forwarded token |
| Locker credential leak | separate secret store, stronger verification, time window, no model exposure | public QR, pre-window, after checkout |
| Stale availability | source freshness, explicit uncertainty, host confirmation | delayed/cancelled calendar |
| Duplicate write | idempotency and transaction constraints | retry after successful commit |
| Malicious calendar URL | SSRF defenses, TLS, allowed sources, bounded fetch | private IP, redirects, oversized response |
| Sensitive logs | redaction, access controls, retention | scan traces and fixtures |
| Abuse/cost | rate limits, bounded agent loops | repeated anonymous requests |
| Emergency mishandling | safety-first escalation, clear fallback | missed urgent cases |

Do not treat prompt instructions as security. No real PII or secrets in repo. Before live pilot, perform privacy/legal review, determine roles and lawful basis, minimize data, establish retention/deletion, vendor agreements and incident response. Review current Airbnb/PMS channel rules; no scraping or unauthorized account access. No guarantee of emergency dispatch or monitoring.
