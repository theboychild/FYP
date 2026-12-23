# Project Memory

This file is a concise handoff of current facts and decisions. Keep it current; put detailed requirements in [PRD.md](./PRD.md), architecture in [ARCHITECTURE.md](./ARCHITECTURE.md), and status in [TASKS.md](./TASKS.md).

## Project identity

- **Project:** Intelligent traffic forecasting system for Kampala, Uganda.
- **Goal:** Forecast traffic conditions from historical data and support analysis/planning.
- **Repository:** [theboychild/FYP](https://github.com/theboychild/FYP).
- **Workspace location:** `System/` is the repository root in the local workspace; user proposal documents remain outside it in `Write-Up/`.

## Verified repository state at planning start

- Public GitHub repository; default branch `main`.
- Initially contained only `README.md`.
- Local clone created in `System/`.
- Local branches created: `develop` and `docs/system-planning` (current work branch).
- These branches have not been pushed. Push permission/credentials have not been verified.
- No Copilot CLI extensions were discovered in the current environment at the time checked.

## Agreed working direction

- Keep six planning documents under `System/docs/`.
- Keep major frontend pages independently routable, testable, and diagnosable.
- Work on focused topic branches, merge reviewed work into `develop`, and promote to `main` only after owner agreement that the integrated system is stable.
- Use non-Ugandan public traffic data only for pipeline prototyping and clearly label its geography.
- Pursue local data access for Kampala-specific validation.

## Candidate data/services (not yet approved for production)

- METR-LA and PEMS-BAY are California benchmark datasets; the DCRNN README points to `.h5` downloads.
- OpenStreetMap can supply road geometry, not traffic observations; ODbL attribution/licence obligations apply.
- TomTom Traffic API is a possible real-time traffic source; Kampala coverage, current version, pricing, and terms must be confirmed.
- Google Routes can return traffic-aware route information; that is not a historical training dataset, and current billing/terms must be reviewed.
- Open-Meteo is a possible optional weather feature source, not a traffic source.
- KCCA, UNRA, and UBOS are local organizations to contact; no permissioned Kampala time-series dataset has yet been confirmed.

## Tool notes

- Playwright is intended for browser-level page tests, not a production dependency.
- OmniRoute and Headroom identities/purposes remain unverified; do not assume functionality.
- Humanizer may help edit clarity but cannot be treated as a source of technical facts.
- Verify extension availability and permissions in the intended development environment before use.

## Decisions still open

- Dataset, permissions, traffic target, geographic scope, and forecast horizons.
- Technology stack, database, hosting, and provider.
- Quantitative accuracy target and stability/release criteria.
- Exact design system and map renderer.

## Update discipline

When a decision is made, record its date, choice, rationale, and impact here. For decisions with significant technical consequences, create a short Architecture Decision Record and link it here. Remove obsolete notes rather than allowing conflicting instructions to accumulate.
