# MVP workflow contracts

## W1 Property knowledge
Resolve public/stay scope; retrieve exact facts or relevant permitted documents; answer with evidence; ask for clarification or escalate missing/conflicting data. Example: parking location, appliance instructions, house rules. Never guess entry codes.

## W2 Check-in/out exception
Resolve verified stay and requested local time (Europe/Athens initially, store UTC plus property timezone). Query confirmed stay, busy intervals, cleaning constraints and explicit policy. Compute feasibility deterministically; if stale or conflicting, ask host. Offer feasible alternative, obtain guest confirmation and host approval if required, revalidate concurrent state, record approved internal change, verify. Do not change external booking without authorized adapter.

## W3 Maintenance
Resolve property/stay, classify issue and urgent safety risk; retrieve safe property-specific instructions only if appropriate. Create deduplicated ticket with description, severity, status, timestamp; notify host via permitted mechanism. Distinguish ticket creation, notification delivery, assignment, and actual repair. Resume status questions from authoritative task record. Emergency: advise immediate local emergency assistance when appropriate and escalate, do not imply continuous monitoring or completed intervention.

## Edge cases
Ambiguous property, expired session, unknown appliance, malicious prompt, stale iCal, simultaneous requests, rejected approval, changed schedule, duplicate retry, network timeout after successful write, cancelled stay, unsupported language, unavailable model. Each gets tests and explicit safe fallback.
