# System Architecture

**Status:** Proposed architecture; implementation stack and provider choices require approval.

## 1. Principles

- Separate ingestion, validation, storage, feature preparation, forecasting, API, and presentation.
- Keep provider-specific code behind adapters; external services are optional dependencies.
- Keep raw source files immutable and make transformations reproducible.
- Make every forecast traceable to data, model version, issue time, and target interval.
- Keep dashboard pages independently routable, testable, and diagnosable.
- Do not confuse road-map geometry with traffic observations.

## 2. Proposed component flow

```mermaid
flowchart LR
  Files[CSV / JSON / HDF5 datasets] --> Adapters[Source adapters]
  Providers[Approved traffic / weather APIs] --> Adapters
  OSM[Road geometry: OpenStreetMap] --> Geo[Road network and segment mapping]
  Adapters --> Validate[Validation and normalization]
  Validate --> Raw[Raw, provenance-preserving storage]
  Validate --> Clean[Normalized observations]
  Geo --> Clean
  Clean --> Features[Feature preparation]
  Features --> Train[Offline training and evaluation]
  Train --> Registry[Versioned model artifacts and metrics]
  Clean --> API[Versioned backend API]
  Registry --> Inference[Forecast inference]
  Inference --> API
  API --> Pages[Independent dashboard routes]
```

## 3. Logical modules

1. **Source adapters:** file import first; optional traffic/weather adapters after coverage, terms, and credentials are validated.
2. **Data validation:** schema and unit checks, timestamp normalization, duplicate handling, quality flags, and import reports.
3. **Road/segment catalogue:** stable internal segment identifiers, geometry, road labels, and external-ID mappings.
4. **Storage:** preserve source snapshots and normalized records. Initial database choice is pending; evaluate PostgreSQL/PostGIS for spatial and multi-user needs versus a simpler local database for a single-machine prototype.
5. **Feature pipeline:** joins by segment and time, temporal/calendar features, and optional weather features. Prevent look-ahead leakage.
6. **Forecasting:** baseline first; subsequent models are selectable/versioned and evaluated using time-based splits.
7. **Backend API:** validation, query/filtering, health reporting, forecast retrieval, and typed error responses.
8. **Web client:** application shell plus page-specific route modules; API client code separated from view components.
9. **Observability:** structured logs, source freshness, ingestion run status, API health, model identity, and user-visible failures.

## 4. Independent page boundaries

Suggested route and module boundaries (exact URL scheme can be finalized during implementation):

| Page | Responsibility | Owns |
|---|---|---|
| Overview | Summary and system status | Summary queries and status cards |
| Traffic map | Geographic view of available traffic | Map layers, segment selection, map query |
| Forecast explorer | Forecasts by segment and horizon | Forecast query, horizon/segment controls |
| History and trends | Historical observations and patterns | Historical filters and charts |
| Model performance | Evaluation results and model metadata | Metrics, holdout-period and model selection |
| Data health | Ingestion, freshness, coverage, and validation | Source/run status and data-quality reports |
| Settings/about | Project configuration and methodology | Non-secret preferences and project information |

Each route should have a dedicated page component and page-specific tests. Shared navigation, API transport, date formatting, and chart primitives may be reused. A failure in one route should not prevent unrelated routes from rendering.

## 5. API boundary proposal

Use `/api/v1` as a provisional prefix. These are resource proposals, not provider URLs or final contracts:

| Resource | Purpose |
|---|---|
| `GET /api/v1/health` | Service and dependency status |
| `GET /api/v1/segments` | Searchable road-segment metadata and geometry references |
| `GET /api/v1/observations` | Historical observations filtered by segment and time |
| `GET /api/v1/forecasts` | Forecasts filtered by segment, issue time, and horizon |
| `GET /api/v1/models` | Model versions, target, training range, and evaluation summaries |
| `GET /api/v1/data-sources` | Source metadata, coverage, freshness, and import status |

Common response fields should include `source_id`, `observed_at` or `issued_at`, `unit`, `segment_id`, and quality/status metadata where applicable. Publish OpenAPI once the backend framework is chosen. Do not expose provider keys to the frontend.

## 6. Candidate data and service sources

Availability and terms must be rechecked before integration.

| Candidate | Useful for | Important limitation / next check |
|---|---|---|
| [KCCA](https://www.kcca.go.ug/) | Request local counts, corridor studies, or data contacts | No public traffic time-series API confirmed. Ask for timestamps, units, location identifiers, coverage, and research-use permission. |
| [UNRA](https://unra.go.ug/) and [UBOS](https://www.ubos.org/) | Road-count reports or transport statistics | Reports may be aggregate rather than segment-level time series; verify format, dates, and licence. |
| [METR-LA / PEMS-BAY via DCRNN](https://github.com/liyaguang/DCRNN#data-preparation) | Prototype forecasting pipeline and compare baseline implementations | California data, not Kampala. DCRNN README describes `.h5` files; do not treat as CSV or local validation. |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Kampala road geometry and labels | Does not provide traffic speed/volume. ODbL attribution and obligations apply. |
| [TomTom Traffic API](https://docs.tomtom.com/traffic-api/documentation/tomtom-maps/v1/product-information/introduction) | Candidate real-time observed speed/travel-time and incident data | Check Uganda market coverage, current API version, account, pricing, request limits, and terms. Historical analytics may be a separate commercial product. |
| [Google Routes traffic-aware polylines](https://developers.google.com/maps/documentation/routes/traffic_on_polylines) | Candidate route-level traffic-aware display | Traffic categories on requested routes are not a historical traffic dataset. Review current billing and retention/use terms. |
| [Open-Meteo](https://open-meteo.com/en/docs) | Optional weather features | Weather is not traffic; validate local relevance, historical availability, attribution/licence, and service limits. |

Create a data-source record for each source containing owner, source URL/contact, collection date, licence/permission, coverage, granularity, units, and retention constraints.

## 7. Forecast/data record model

Minimum conceptual observation fields:

- `segment_id`
- `observed_at` (UTC instant) and original source timestamp/timezone if supplied
- `source_id`
- measured target/value and explicit unit (e.g. speed in km/h or count per stated interval)
- optional quality flags and ingestion-run identifier

Minimum conceptual forecast fields:

- `segment_id`, `target`, and `unit`
- `issued_at`, `valid_at`, and horizon
- predicted value and optional interval/confidence metadata when supported
- `model_id`/version, training-data range, and source/feature provenance

Never infer that a missing reading means zero traffic. Do not store personal or vehicle-identifying information for this project.

## 8. Error handling and diagnostics

- Adapters return typed success/error results with provider, operation, and retryability metadata; do not replace errors with empty successful data.
- Ingestion records failed rows and a summary; preserve raw input for audit when legally permitted.
- The API distinguishes invalid request, missing resource, unavailable dependency, and internal errors.
- Pages render local error boundaries and a retry path; only the affected page/section should fail.
- External APIs are mocked in tests; operational checks may be opt-in and must never be required for unit/CI tests.

## 9. Provisional implementation layout

Finalize after selecting frameworks:

```text
frontend/
  src/app/                 # router and shared shell
  src/pages/<page>/        # independent route/page modules
  src/components/          # reusable UI primitives
  src/api/                 # typed API client
backend/
  app/api/v1/              # HTTP routes and schemas
  app/services/            # use cases
  app/sources/             # file/provider adapters
  app/data/                # validation and repositories
ml/
  src/                     # features, baselines, training, evaluation
  tests/
data/
  README.md                # acquisition and provenance guidance only
  raw/                     # ignored locally unless redistribution is allowed
docs/
tests/
```

## 10. Open architecture decisions

- Frontend/backend frameworks and package managers.
- Database and migration strategy.
- Model framework and serving cadence.
- Segment identity and map matching approach.
- Whether a live provider is required and which provider covers Kampala.
- Hosting, secrets management, authentication, and backup requirements.
