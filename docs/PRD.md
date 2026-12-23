# Product Requirements Document

**Status:** Draft for project-owner and supervisor review
**Product:** Kampala Traffic Forecasting System
**Last updated:** 2026-12-23

## 1. Product summary

Build an academic prototype that analyses historical traffic observations and forecasts traffic conditions for selected road segments in Kampala, Uganda. The system should make its data sources, freshness, geographic coverage, and forecast limitations visible so that users can interpret results responsibly.

The project is a forecasting and analysis tool, not an official traffic-control, emergency-response, or navigation service.

## 2. Problem and intended users

Traffic planners and road users have limited access to clear, location-specific views of traffic patterns and likely near-term conditions. The system aims to turn available observations into interpretable historical summaries and forecasts.

Primary users:

- **Transport planner/researcher:** explores patterns, forecasts, and model performance.
- **Road user/demo viewer:** checks displayed traffic conditions and forecast freshness.
- **Project administrator:** checks data-source health and configuration.
- **Project evaluator:** verifies provenance, methodology, limitations, and evaluation results.

## 3. Goals

- Ingest documented traffic data from files and, if access and terms permit, external providers.
- Normalize observations to a consistent road-segment and timestamp model.
- Produce and evaluate reproducible forecasts against time-ordered holdout data.
- Present separate, independently testable pages for the main system tasks.
- Make source, timestamp, coverage, model version, and uncertainty/limitations visible.
- Support an eventual Kampala-specific evaluation without misrepresenting non-Ugandan benchmark results.

## 4. Non-goals

- Guaranteeing real-time coverage of every Kampala road.
- Replacing official KCCA, UNRA, police, or navigation services.
- Providing emergency dispatch, individual driver tracking, or license-plate/person-level analytics.
- Claiming Kampala forecasting accuracy based only on METR-LA, PEMS-BAY, synthetic data, or another city's data.
- Depending on a paid external API before its Kampala coverage, cost, retention terms, and access are verified.

## 5. Scope and priorities

### MVP — required

1. Import a documented CSV/JSON file and retain its provenance.
2. Validate schema, timestamps, units, duplicates, missing values, and geographic identifiers.
3. Generate a transparent baseline forecast and compare it with a time-ordered holdout.
4. Expose health, road/segment metadata, observations, and forecasts through a versioned API.
5. Provide separate dashboard routes for overview, map/current conditions, forecasts, history, model performance, and data health.
6. Show loading, empty, stale-data, and error states rather than fabricated success states.
7. Provide a repeatable local setup and test instructions.

### Later, subject to data and project approval

- Authenticated provider adapters for live traffic or historical traffic analytics.
- Weather as an optional forecasting feature.
- Alerts, user accounts, route travel-time predictions, and deployment.

## 6. Functional requirements

- **FR-01 Data sources:** Every imported dataset records source name, source URL or contact, acquisition date, licence/permission, geographic coverage, units, and any transformation.
- **FR-02 Validation:** Invalid rows are reported with actionable reasons; ingestion must not silently discard or invent measurements.
- **FR-03 Time:** Store observation instants in UTC; display using `Africa/Kampala`. Preserve the source's original timestamp and timezone interpretation.
- **FR-04 Forecasts:** Identify target segment, target variable, issue time, forecast time/horizon, model version, units, and data provenance.
- **FR-05 Evaluation:** Split by time; prevent future observations from leaking into training features. Report at least MAE and RMSE, with a documented percentage metric only where its denominator is safe.
- **FR-06 Pages:** Each dashboard page has its own route, page-level module, API query boundary, and tests. Shared shell/components are allowed; page-specific behavior must not be hidden in one monolithic page component.
- **FR-07 Status:** Show data freshness and provider/model failure state on the page that depends on it.
- **FR-08 Map:** Display road geometry separately from traffic measurements; distinguish unavailable traffic values from free-flow or zero traffic.

## 7. Quality requirements

- Secrets stay outside source control and are never exposed in browser bundles or logs.
- API errors have stable, documented responses; logs include request/correlation context without sensitive data.
- Core ingestion and forecast logic can run and be tested without network access.
- The UI is responsive and keyboard accessible; use semantic labels and non-colour cues for map/chart states.
- Tests use fixtures or mocks by default. CI must not depend on paid API calls or external service availability.
- Dataset and provider licences/terms are reviewed before distribution or model training.

## 8. Success and acceptance criteria

The MVP is acceptable when:

- A new developer can follow the documented setup and run the test suite.
- A sample dataset can be ingested with a provenance record and validation report.
- A baseline forecast can be reproduced and evaluated on a time-based holdout.
- The required pages work independently and display loading, empty, error, and stale-data states as applicable.
- Every displayed forecast identifies its data geography and model version.
- No benchmark or synthetic result is described as observed Kampala performance.

Numeric accuracy targets are **not set yet**; agree them after obtaining representative Kampala observations and establishing a naive baseline.

## 9. Data and API assumptions

See [ARCHITECTURE.md](./ARCHITECTURE.md) for candidate sources and boundaries. Publicly available benchmark data can unblock pipeline development, but local traffic observations are needed for Kampala-specific evaluation. Source coverage, data access, and retention rights are open items, not assumed facts.

## 10. Open product decisions

- Which Kampala corridors and forecast horizons are in scope?
- What target is available locally: speed, vehicle count/flow, travel time, or congestion category?
- Can KCCA, UNRA, UBOS, or a local research partner share timestamped observations and grant research-use permission?
- Is a live provider required, or is a replayable historical demonstration sufficient?
- What platform, hosting, budget, and user-authentication requirements apply?
- What quantitative improvement over the naive baseline is acceptable?
