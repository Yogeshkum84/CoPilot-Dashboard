# Changelog

## v20.2 — November 2026

### Fixed
- **Exclude did nothing for UPNs with an apostrophe** (e.g. `o'brien@contoso.com`). The apostrophe was stripped before the call, so the stored UPN never matched. It is now escaped.
- **Global search** now matches UPNs regardless of case, and waits 250 ms after typing stops before re-rendering.
- **Dates**: `DD/MM/YYYY` and `MM/DD/YYYY` values are parsed as UTC midnight, the same as `YYYY-MM-DD`. Mixed-format files can no longer shift "days since last active" by one day.

### Changed
- **Executive Summary**
  - Thousands separators on every count (e.g. "1,340 reclaimable").
  - The at-risk decision now reads as annual licence spend on at-risk holders and states the 50% recovery weighting used to rank it.
  - When ROI is negative, the headline says modelled value is below licence cost and gives both figures.
- **Nexloft brand and theme**: cyan/violet palette, Nexloft hummingbird logo (and browser-tab icon) on the upload screen, sidebar, print cover and PNG slide pack; nexloft.uk and hello@nexloft.uk contacts. Personal links removed.
- Reclaim report text is now vendor-neutral ("contact your Copilot adoption team").
- Sample data, examples and default persona keywords are now industry-neutral (frontline keywords: frontline, field, crew, driver, operative, technician, warehouse, store, shift, associate, nurse, carer — edit them in Personas settings to suit your organisation).

### Removed
- Seven dead function declarations (`renderAll`, `setHmMode`, `vivaRowsInScope`, `renderEvidenceLadder`, `renderDeptValueLeaderboard`, `entraFileDate`, `entraHealthChecks`). Each was defined twice at top level, so the later copy always ran; behaviour is unchanged.

### Verified
- Side-by-side run of v20.1 and v20.2 on 8,500 synthetic users: identical users, licences, utilisation, reclaimable, qualified demand, net position, annual value and ROI. All 26 pages render with no errors.

### Known follow-ups
- Later releases wrap `renderAll` (7 times), `nav` (4) and `mergeData` (3) instead of editing them. Consolidating these is planned for v21.
- SheetJS CDN fallback has no SRI hash by default; see the header comment in the HTML to pin it.

---

## v19.0 – v20.1 — August to November 2026
Highlights, taken from the release notes in the code:
- **v19.0–19.3**: Executive Summary with decisions and slide pack; Licence Optimisation (segments, Licence Value Score, net position); Licence Allocation with nominations and review; Personas & Use Cases; Agent Governance; Viva by Department; Metric Dictionary; settings persistence.
- **v19.4–19.5**: test and review fixes; disabled accounts excluded from demand; unusual-volume exclusion; configurable churn window.
- **v20.0**: accessibility (focus outlines, skip link, minimum font sizes, reduced motion), heatmap rework, reclaim of never-used licences.
- **v20.1**: multi-department filter with search and persisted selection.

## v18.x — August 2026
- Value engine based on Admin Centre usage, with Viva optional; daily caps and presets.
- Entra ID users as the identity spine (department, job title, manager, account enabled).
- Data Health page: schema checks, freshness, coverage, reconciliation.
- One Champion rule used everywhere; department roll-ups in snapshots and Trends.
- Per-page error isolation, so one failing panel no longer blanks the dashboard.

## v8 — July 2026
Trends, Snapshot Manager, 5-state Licence Reclaim workflow, Trend Report and Reclaim Action Plan exports.

## v6 — July 2026
15-page base dashboard: Licence Recovery, Value Calculator, Copilot Agents, folder loader, Executive Brief and PDF export.
