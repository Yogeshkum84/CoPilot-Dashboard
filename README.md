<img src="docs/nexloft-logo.png" width="48" height="48" alt="Nexloft logo" align="left"/>

# Copilot Adoption Dashboard — by Nexloft
<br clear="left"/>

> A single HTML file that turns your Microsoft 365 Copilot admin exports into an executive summary, licence decisions and a value case. Everything runs in your browser: no install, no server, no data leaves the machine.

![Version](https://img.shields.io/badge/version-v20.2-0e7490?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-6d28d9?style=flat-square)
![Zero Install](https://img.shields.io/badge/install-none-0e7490?style=flat-square)
![Privacy](https://img.shields.io/badge/data-local%20only-6d28d9?style=flat-square)

![Executive Summary (synthetic demo data)](docs/executive-summary.png)
<sub>Screenshot uses generated demo data, not a real tenant.</sub>

---

## Quick start

1. Download **[`Copilot_Adoption_Dashboard_v20.2.html`](./Copilot_Adoption_Dashboard_v20.2.html)**.
2. Open it in Edge or Chrome (Firefox and Safari work; folder loading needs Edge, Chrome or Safari).
3. Click **Select Folder** and pick the folder with your exports, or drop files into the slots.
4. Click **Load Dashboard**. No data yet? Click **Use Sample Data**.

For `.xlsx` files, put [`xlsx.full.min.js`](https://cdn.sheetjs.com/) (SheetJS 0.20.3+) next to the HTML file. Without it the dashboard falls back to the SheetJS CDN; CSV files never need it.

---

## What's inside — 26 pages

| Group | Pages |
|---|---|
| **Summary** | Executive Summary · Overview |
| **Adoption** | Consumption · User Directory · App Adoption · Prompts · Retention · Champions |
| **Licences** | Licence Optimisation · Licence Allocation · Licence Reclaim · Readiness |
| **Value & trends** | Value Calculator · Trends · Snapshot Manager |
| **People & personas** | Personas & Use Cases · Org Breakdown · Focus Group |
| **Agents** | Copilot Agents · Agent Governance |
| **Viva Insights** *(optional)* | Copilot Actions · Product Heatmap · Meetings & Teams · Viva by Department |
| **Data & definitions** | Data Health · Metric Dictionary |

### Highlights

- **Executive Summary** — six headline KPIs, each tagged *Measured*, *Derived* or *Modelled*, plus the top three decisions for the month with owner and £ impact, and a 4-slide 16:9 PNG pack for the monthly service review.
- **Licence decisions end to end** — Licence Value Score and segments (thriving, building, at risk, dormant, auto-reclaim), net licence position (reclaimable vs qualified demand), a ranked allocation list with nominations, and a 5-state reclaim workflow.
- **Value without Viva** — a usage model built on Admin Centre data, with daily caps, presets and calibration; Viva action detail is added where users match.
- **Entra ID spine** — department, job title and manager on every page; disabled accounts holding a licence are flagged automatically.
- **Multi-department filter** — select several departments at once; the filter applies everywhere, including exports and slides.
- **Trends** — save a monthly snapshot (JSON), load earlier ones, and see month-on-month deltas, including per department.
- **Data Health** — which files were loaded, row counts, freshness, coverage and reconciliation notes.
- **Accessibility** — keyboard focus outlines, a skip link, readable minimum font sizes and reduced-motion support.

### Exports

CSV (all users, active, champions, licence planning, cohort, agents, user value, reclaim outreach, allocation shortlist and review) · Markdown (Executive Brief, Trend Report, Reclaim Action Plan) · Snapshot JSON · Print/PDF with cover page · PNG slide pack.

---

## Getting your data

Load any combination — file types are detected from column headers, in any order.

| File | Where | Unlocks |
|---|---|---|
| Active User Report | Admin Centre → Reports → Copilot | Core adoption metrics |
| User Details | Admin Centre → Reports → Copilot | User GUID, per-app dates |
| Readiness Report | Admin Centre → Reports → Copilot | Confirmed licence assignment |
| **Entra ID users** | Entra admin centre or Graph PowerShell | Departments, job titles, managers, disabled accounts |
| Agent Activity / Declarative Agents (3 files) | Admin Centre → Reports → Copilot → Agents | Agents and Agent Governance |
| User Search Data | Admin Centre → Reports → Copilot | Search usage |
| Viva Insights export | Viva Insights → Analyst → Copilot metrics | Action-level detail (optional) |
| Focus Group list | Your own Excel/CSV | Named cohort reporting |

Step-by-step instructions, column maps and a Graph PowerShell script for Entra are in **[EXPORT_GUIDE.md](./EXPORT_GUIDE.md)**.

---

## Monthly workflow

1. Export this month's files and load them.
2. In **Snapshot Manager**, load last month's snapshot JSON, then save this month's.
3. Review **Executive Summary**; download the slide pack for the service review.
4. Work the **Licence Reclaim** pipeline and **Licence Allocation** shortlist.
5. Export the Trend Report and Reclaim Action Plan for the steering pack.

---

## Privacy and security

- **Local processing only.** A Content Security Policy blocks all network requests from the page (`connect-src 'none'`). The only external resource is the optional SheetJS CDN fallback for `.xlsx`.
- **Imported text is neutralised** on load (markup characters replaced) before anything is rendered.
- **What the browser remembers:** page settings, value-model minutes, department selection, Viva department mapping and **Licence Allocation nominations (which include user UPNs and names)** are kept in the browser's local storage for this file. Clear site data for the file, or use a private window, on shared machines.
- **Snapshots** are JSON files you download and manage; they contain per-user licence and reclaim state.
- **Pinning SheetJS:** to enforce Subresource Integrity on the CDN fallback, paste its `sha384` into `XLSX_SOURCES` — instructions are in the comment at the top of the HTML file.

---

## Customising the brand

The Nexloft logo is embedded in the HTML as a data URI (`<img class="nx-mark">`, the slide header and the browser-tab icon), so the file stays self-contained. Brand colours are CSS variables at the top of the file (`--bl` cyan, `--vi` violet). Swap both to white-label the dashboard.

---

## Version history

Full notes in **[CHANGELOG.md](./CHANGELOG.md)**.

- **v20.2** (Nov 2026) — Nexloft brand and theme; Exclude fix for UPNs with apostrophes; clearer Executive Summary figures; date and search fixes; dead code removed.
- **v19–v20.1** (Aug–Nov 2026) — Executive Summary, Licence Optimisation and Allocation, Personas, Agent Governance, Viva by Department, Metric Dictionary, settings persistence, accessibility, multi-department filter.
- **v18** (Aug 2026) — Value engine that works without Viva, Entra ID integration, Data Health, one Champion rule everywhere.
- **v8** (Jul 2026) — Trends, Snapshot Manager, Licence Reclaim workflow.
- **v6** (Jul 2026) — 15-page base dashboard.

Earlier builds (v6, v7, v8) and the v8 design document are in **[`archive/`](./archive/)**.

---

## Contributing

Bug reports and feature requests are welcome via [Issues](https://github.com/Yogeshkum84/CoPilot-Dashboard/issues). Please never attach real tenant exports — use **Use Sample Data** to reproduce problems.

---

## License

MIT © 2026 Yogesh Kumar, trading as Nexloft — [nexloft.uk](https://nexloft.uk) · hello@nexloft.uk. See [LICENSE](./LICENSE).
