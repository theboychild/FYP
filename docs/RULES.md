# Project Rules

These rules apply to implementation and documentation in this repository. Where a decision is still open, document the choice and rationale before making it a long-lived dependency.

## 1. Scope and truthfulness

- Treat [PRD.md](./PRD.md) as the product-scope source of truth and [ARCHITECTURE.md](./ARCHITECTURE.md) as the proposed system-boundary reference.
- Clearly label assumptions, synthetic data, external benchmark results, and provider-derived data.
- Never describe non-Ugandan benchmark performance as Kampala performance.
- Do not add a provider, framework, or paid service without recording its purpose, terms, cost/limits, and fallback.
- Update the relevant docs when behavior or an agreed architecture decision changes.

## 2. Modules and pages

- Keep ingestion, normalization, model training/inference, API, and UI responsibilities separate.
- Each dashboard page has its own route/module, data-loading boundary, loading/empty/error states, and tests.
- Share primitives and explicit API-client utilities; do not put unrelated page state and fetching in a single large component.
- Use stable internal IDs for road segments; do not rely on display names as keys.
- Keep provider-specific request/response mapping inside adapters.
- UI pages must not call traffic vendors directly or contain credentials.

## 3. Data and machine learning

- Preserve original data and record source, licence/permission, acquisition time, units, coverage, and transformations.
- Validate schema, timezone, units, nulls, duplicates, and geography; surface validation failures.
- Store instants in UTC and display local times in `Africa/Kampala`.
- Never turn missing observations into zero without an explicit, justified transformation.
- Split time-series data chronologically; fit preprocessing only on training data.
- Compare models to a documented naive baseline; report metric definitions and evaluation period.
- Version model artifacts and record training-data range and feature definitions.
- Do not commit credentials, private datasets, or large raw datasets. Commit only data that is small, licensed for redistribution, and approved.

## 4. API and errors

- Version public application endpoints and document schemas/OpenAPI.
- Validate external inputs at the boundary and return actionable, stable error responses.
- Do not silently catch errors, return fake successful defaults, or hide stale data.
- Include time, units, source, and model identity in data contracts when relevant.
- Keep network calls behind testable client/adaptor boundaries; default tests to fixtures/mocks.

## 5. Security, privacy, and licensing

- Store secrets in local environment configuration or an approved secrets manager; provide only a sanitized example environment file.
- Ignore local secrets, datasets with restricted licences, caches, virtual environments, and generated model artifacts.
- Never collect or expose personally identifying driver/vehicle information.
- Review provider terms, attribution, retention, and redistribution restrictions before use.
- Display OpenStreetMap attribution and comply with ODbL when using OSM data.

## 6. Tests and quality

- Add focused tests for introduced behavior and edge cases.
- Keep unit tests deterministic and offline.
- Test API success, validation, empty, unavailable-provider, and failure cases.
- Test each page independently, including direct route navigation and its error/empty/loading states.
- Use Playwright for browser-level flows after installation and configuration; isolate each page's tests.
- Run the smallest relevant checks before asking for review; document any check that could not be run.

## 7. Branch and review workflow

- `main` contains only agreed stable work.
- `develop` is the integration branch; topic branches are based on `develop`.
- Use one focused branch per system part/feature (e.g. `docs/system-planning`, `feature/data-pipeline`, `feature/backend-api`, `feature/forecasting`, `feature/frontend-pages`, `feature/playwright-tests`).
- Merge a topic branch to `develop` only through a reviewed pull request with tests and acceptance criteria.
- Promote `develop` to `main` through a separate review after the owner agrees the integrated result is stable.
- Avoid direct commits to `main`; resolve conflicts in the topic branch and rerun checks.
- Keep branches focused and short-lived; use a new branch for follow-up work rather than accumulating unrelated changes.
- PRs must state purpose, scope, testing, data/API impact, screenshots for UI changes, and documentation updates.

## 8. Extensions and developer tools

Requested tools are workflow aids, not runtime dependencies:

| Tool | Intended use | Status / rule |
|---|---|---|
| Playwright | Route-level browser tests | Use only after verifying installation; keep tests in the test suite and mock external APIs. |
| OmniRoute | Not yet defined for this project | Exact extension, provider, and data handling are unverified. Do not wire into application logic until owner confirms its identity and purpose. |
| Headroom | Not yet defined for this project | Exact extension and intended behavior are unverified. Do not assume it means a UI header behavior. |
| Humanizer | Review clarity of user-facing copy/docs | Editorial aid only; must not change requirements, technical facts, or data claims. |
| Mermaid | Architecture/data-flow diagrams | Use in Markdown when a diagram clarifies boundaries. |
| Markdown lint | Consistent documentation formatting | Add a linter only when project tooling is selected; do not add dependencies just for these drafts. |

The current extension discovery check found no extensions. Verify actual availability in the intended VS Code/Copilot environment before depending on any extension.

## 9. Change management

- Keep decisions that affect modules, APIs, datasets, or licenses in [MEMORY.md](./MEMORY.md), and add an ADR when the rationale is significant.
- Update [TASKS.md](./TASKS.md) when work status or dependencies change.
- Do not use TODOs as substitutes for errors or user-visible status.
- Do not change unrelated files or include downloaded datasets by default.
