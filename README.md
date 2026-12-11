# Hospitality Agent

A learning-first, production-oriented autonomous guest and property operations platform for short-term rentals.

**Status:** design and discovery; no application implemented, customers onboarded or benchmarks achieved yet.

## Why this project exists
Build the skills needed for Applied AI Engineer, AI Engineer and Forward Deployed Engineer roles, produce a credible portfolio, and investigate a commercial product for Greek short-term rental managers. The owner directs technical decisions and uses Codex to implement code; understanding, testing and defending the architecture are mandatory.

## Product
Hosts managing roughly 3–20 properties configure property knowledge and operations. Guests use an optional mobile web concierge via a permanent property QR code or a reservation-specific invitation before arrival. No mandatory account or app installation. The agent answers grounded questions, investigates check-in/out exceptions and creates or tracks maintenance requests, with explicit policy enforcement and human approvals.

## Start here
1. Read [AGENTS.md](AGENTS.md) and [START_WITH_CODEX.md](START_WITH_CODEX.md).
2. Review [product brief](docs/product/brief.md), [requirements](docs/product/requirements.md) and [architecture](docs/architecture/system.md).
3. Follow [ROADMAP.md](ROADMAP.md), one milestone at a time.
4. Review [decision records](docs/decisions/README.md) and [evaluation plan](evaluations/README.md).

## Proposed design
React/TypeScript guest and host interfaces; Python/FastAPI/Pydantic backend; PostgreSQL for authoritative business data and state; pgvector and keyword search for property knowledge; model SDK and bounded tool-calling runtime. Start with a modular monolith, not microservices. Model and embedding selection remain benchmark-driven. Direct Airbnb API access is not assumed.

## Repository map
- `docs/product`: personas, scope, workflows, pilot strategy.
- `docs/architecture`: system, data, retrieval, security, agent runtime.
- `docs/decisions`: proposed ADRs and template.
- `docs/learning`, `docs/interview`: curriculum and explanation practice.
- `backend`, `frontend`, `infrastructure`: intentionally empty implementation scaffolds.
- `data/synthetic`, `evaluations`, `experiments`, `tests`: evaluation assets and plans.

## Evidence and public claims
Only publish measured results, actual deployments and verified customer outcomes. Do not commit guest data, credentials, calendar URLs, invitation tokens or private customer documents. No license has been selected; decide before public distribution or external contributions.
