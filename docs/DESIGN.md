# Product and Interface Design

**Status:** Initial interaction specification; visual styling should be validated with the project owner.

## 1. Design goals

- Make it obvious what is observed, forecast, stale, unavailable, or illustrative.
- Keep major pages independent so an error in one feature does not break navigation or debugging elsewhere.
- Support desktop-first analysis while remaining usable on mobile.
- Prefer readable labels, accessible charts, and map cues over decorative density.

## 2. Navigation and routes

Use a persistent application shell with project name, primary navigation, and a compact system/data-status indicator. Each item opens a separate route:

| Route (proposed) | Page | Primary task |
|---|---|---|
| `/` | Overview | Understand system status and key available summaries |
| `/traffic` | Traffic map | Inspect available segment conditions geographically |
| `/forecasts` | Forecast explorer | Select a segment and inspect forecast values/horizons |
| `/history` | History and trends | Explore historical observations over time |
| `/models` | Model performance | Compare model versions and evaluation results |
| `/data-health` | Data health | Inspect source freshness, coverage, and validation |
| `/settings` | Settings/about | Review methodology and non-secret user preferences |

Routes are provisional. Direct navigation, browser refresh, and back/forward navigation must work.

## 3. Page specifications

### Overview

- Show data freshness, last successful ingestion, and forecast availability.
- Use links to the dedicated map, forecast, history, model, and health pages.
- Do not show a number as current if the source timestamp is stale or unknown.

### Traffic map

- Use road geometry as a separate layer from measured traffic.
- Provide a legend with units and source timestamp; show unavailable values distinctly.
- Selecting a segment opens a details panel with observations/forecast links.
- Include OSM attribution where OSM data is displayed.
- Provide a list/table alternative for keyboard and screen-reader access.

### Forecast explorer

- Require/guide segment and forecast-time selection.
- Label issue time, valid time, horizon, target, unit, model version, and geography.
- Distinguish forecast values from historical measurements and show an uncertainty band only when calibrated data supports it.

### History and trends

- Allow time range and segment filtering.
- Display gaps and source changes; avoid interpolation that implies measured values.
- Provide chart labels, units, accessible summaries, and a data table/download only where licensing permits.

### Model performance

- Show evaluation period, dataset geography, target, model version, baseline, and metric definitions.
- Keep results from different datasets/targets clearly separated.
- Never imply transfer from California benchmarks validates Kampala performance.

### Data health

- Show source status, last import, coverage, validation summary, and failure reason.
- Distinguish "no data", "stale data", "source unavailable", and "request failed".

### Settings/about

- Explain methodology, limitations, and data attribution.
- Never display API keys or secrets.

## 4. Shared visual and interaction rules

- Use semantic headings and consistent navigation.
- Use restrained, high-contrast color tokens; validate contrast to WCAG AA for normal text.
- Traffic colors require text/icon/line-style equivalents; color alone must not encode meaning.
- Use one timestamp format consistently and show timezone where it affects interpretation.
- Keep filters local to the page unless a shared filter is explicitly required and persisted.
- Preserve filter context when opening a segment detail and provide a clear reset action.
- Make empty, loading, failure, stale, and partial-data states visually distinct.
- Confirm destructive actions and avoid destructive controls in the read-only dashboard MVP.

## 5. Responsive and accessibility behavior

- At small widths, collapse navigation into an accessible menu and stack panels.
- Charts must have titles, units, meaningful labels, keyboard-accessible controls, and a tabular alternative.
- Map interactions must have non-map alternatives; do not require drag or hover alone.
- Respect reduced-motion preferences and maintain visible keyboard focus.
- Use form labels, describe validation errors in text, and keep focus management predictable.

## 6. Reusable UI versus independent pages

Reusable elements may include the shell, status badges, filter controls, chart primitives, date/unit formatters, and error/loading components. Each page must still own its query, page state, domain presentation, route-level error boundary, and tests. Avoid a single universal dashboard component with page behavior selected through many flags.

## 7. Design decisions pending

- Branding, final palette, typography, and logo.
- Whether maps use Leaflet, MapLibre, or another approved map renderer.
- Exact congestion thresholds; derive from the chosen local measure and document them.
- Which filters should persist between visits.
- Final responsive breakpoints after implementation and testing.
