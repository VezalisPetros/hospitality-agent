# Guest access and onboarding

Host registers organization, adds properties and manuals, configures policies, confirms reservations and generates invitations. Each property receives a permanent QR. Each confirmed stay receives a revocable invitation link (optional QR). On mobile, link is primary. A guest may use the concierge before arrival, during stay and until access expires; app remains optional.

## Access modes
- Public property QR: only deliberately public content, no guest identity, no private reservation information or entry codes. Allow general assistance with abuse controls; require verified stay for private tasks.
- Stay invitation: high-entropy token, stored as hash, short redemption lifetime, revocable and scoped to reservation. Exchange for secure session, avoid token leakage through logs/referrers. Handle link scanners without consuming token on passive GET. Possession alone is insufficient for sensitive access; choose a proportionate additional verification method with host during design.
- Arrival credentials: separate encrypted store or host-controlled secure delivery. Check confirmed stay, authorization window, host release and stronger verification. No secret in RAG, prompts or traces. Revoking web access cannot revoke a copied physical code; host must rotate codes or use time-limited codes where supported.

## Integration stages
1. Manual confirmed stay entry and share invitation through permitted channels.
2. Read-only iCal synchronization creates candidate records, host confirms genuine bookings; no reliable guest email/identity. Track freshness, duplicates, updates and cancellations. Protect calendar URLs as credentials; prevent SSRF with outbound allowlisting/validation and bounded fetches.
3. Authorized PMS integration receives confirmed reservation events and permitted contact information; webhook verification, event deduplication and reconciliation.

Send welcome emails only when contact source and use are permitted; do not solicit Airbnb guest contact details in violation of policy or redirect bookings/payments. Check current channel rules before pilot. Direct booking email is a potential easier path. QR adoption is a commercial risk; test guest usage. Keep alternative host communication and accommodation access available.
