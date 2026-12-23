# Project Tasks

**Status:** Backlog; all tasks are initially not started. Update task status and evidence as work proceeds.

## Working agreement

- Use `Todo`, `In progress`, `Blocked`, and `Done`.
- A task is done only when its acceptance criteria are met and evidence (test, approval, data source, or PR) is recorded.
- Branch names below are examples; each focused system part gets its own topic branch from `develop`.
- Do not begin provider-dependent work until coverage, access, terms, and cost are checked.

## Phase 0 — Confirm scope and access

- [ ] **Confirm target and outcomes** — Agree target roads, users, forecast target, horizon, and project success measures with supervisor/owner.<br>
  **Accept when:** decisions are recorded in [PRD.md](./PRD.md).
- [ ] **Request Kampala observations** — Contact KCCA, UNRA, UBOS, or relevant local research partners for timestamped traffic counts/speeds and permitted use.<br>
  **Accept when:** response, dataset, or documented no-access outcome is recorded with units, period, locations, and permissions.
- [ ] **Record benchmark provenance** — Download METR-LA/PEMS-BAY separately for pipeline development if desired; record origin/licence/file format and retain the dataset outside Git unless redistribution is approved.<br>
  **Accept when:** a manifest and local acquisition instructions are available; benchmark results are labelled non-Kampala.
- [ ] **Verify candidate API coverage and terms** — Check current TomTom coverage/pricing/terms; assess Google Routes use only for route-level display; assess Open-Meteo and OSM requirements.<br>
  **Accept when:** each source is approved, rejected, or deferred in [ARCHITECTURE.md](./ARCHITECTURE.md).
- [ ] **Confirm extension identities** — Verify the exact Playwright, OmniRoute, Headroom, and Humanizer extensions in the target environment.<br>
  **Accept when:** each has a confirmed owner/source, purpose, permission scope, and install status; unresolved tools remain optional.

## Phase 1 — Architecture and repository foundation

- [ ] **Approve stack and interfaces** (`develop`) — Select frontend/backend/database/model stack and establish API contract.<br>
  **Accept when:** architecture decisions and local run instructions are agreed.
- [ ] **Create repository scaffolding** (`feature/project-scaffold`) — Add source/test folders, dependency manifests, ignore rules, and safe example configuration.<br>
  **Accept when:** clean clone can install/run checks without real credentials or raw datasets.
- [ ] **Define observation and forecast schemas** (`feature/data-contracts`) — Define units, time semantics, segment IDs, provenance, quality flags, and OpenAPI schema.<br>
  **Accept when:** sample valid/invalid payloads and contract tests exist.

## Phase 2 — Data and forecasting

- [ ] **Build file ingestion** (`feature/data-pipeline`) — Support an approved CSV/JSON source and report validation errors.<br>
  **Accept when:** fixture-driven import preserves provenance and rejects malformed rows visibly.
- [ ] **Add road-segment catalogue** (`feature/road-network`) — Load approved geometry and map source identifiers to stable internal segment IDs.<br>
  **Accept when:** duplicate/unmatched IDs are reported and map attribution is documented.
- [ ] **Build preprocessing pipeline** (`feature/data-processing`) — Normalize timestamps/units, handle gaps without inventing readings, and generate reproducible features.<br>
  **Accept when:** deterministic tests cover timezones, duplicates, gaps, and chronological splits.
- [ ] **Implement naive baseline** (`feature/forecasting`) — Define a target-compatible baseline and time-ordered evaluation.<br>
  **Accept when:** MAE/RMSE and metric definitions are produced for a documented holdout.
- [ ] **Train and compare candidate models** (`feature/forecasting`) — Add models only after baseline and dataset checks.<br>
  **Accept when:** artifacts, data range, configuration, metrics, and limitations are reproducible.
- [ ] **Add provider adapter if approved** (`feature/traffic-provider`) — Implement one provider behind the source interface.<br>
  **Accept when:** test coverage uses mocks, secrets remain server-side, and market coverage/terms are documented.

## Phase 3 — API and independent pages

- [ ] **Implement versioned backend API** (`feature/backend-api`) — Health, segments, observations, forecasts, models, and data-source resources.<br>
  **Accept when:** schema and failure responses are documented and contract tests pass.
- [ ] **Build shared frontend shell** (`feature/frontend-shell`) — Navigation, route handling, responsive layout, and status display.<br>
  **Accept when:** all routes load directly and navigation works with keyboard.
- [ ] **Build overview and data-health pages** (`feature/frontend-status-pages`) — Show freshness, ingestion state, and actionable failures.<br>
  **Accept when:** empty, stale, partial, loading, and error states have tests.
- [ ] **Build map page** (`feature/frontend-map`) — Render road geometry and available measured values with attribution.<br>
  **Accept when:** map/list alternatives and missing-data states work without external live traffic.
- [ ] **Build forecast and history pages** (`feature/frontend-analysis-pages`) — Separate historical and forecast visuals.<br>
  **Accept when:** targets, units, timezones, source geography, and model identity are visible.
- [ ] **Build model performance page** (`feature/frontend-models`) — Explain holdout, baseline, and metrics.<br>
  **Accept when:** results are not conflated across datasets or geographies.

## Phase 4 — Quality and delivery

- [ ] **Add route-isolated browser tests** (`feature/playwright-tests`) — Use Playwright with provider mocks and page-specific suites.<br>
  **Accept when:** core routes, navigation, loading/error states, and key interactions are covered in CI.
- [ ] **Review accessibility and responsive behavior** (`feature/accessibility`) — Keyboard, contrast, screen-reader labels, chart alternatives, small screens.<br>
  **Accept when:** issues are resolved or documented and retested.
- [ ] **Document deployment and operations** (`docs/deployment`) — Environment configuration, secrets, migrations, backup, monitoring, and rollback.<br>
  **Accept when:** a clean environment can be deployed from documented instructions.
- [ ] **Stability review and release** (`release/stable-mvp`) — Verify project acceptance criteria and owner approval.<br>
  **Accept when:** `develop` is reviewed, checks pass, and the owner explicitly approves promotion to `main`.

## Dependencies and blockers

- Kampala-specific evaluation depends on acquiring representative local traffic data.
- Map traffic overlays depend on segment geometry and a matching observation/provider data contract.
- Provider integration depends on coverage, access, credentials, cost, and terms review.
- Final architecture depends on project constraints and supervisor approval.
- Do not mark a task blocked only because an optional extension is unavailable; use a documented manual/test alternative.
