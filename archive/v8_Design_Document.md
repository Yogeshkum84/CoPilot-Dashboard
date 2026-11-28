# Copilot Adoption Dashboard v8 — Trends & Licence Reclaim Design Document

**Author:** Yogesh Kumar
**Version target:** v8
**Date:** July 2026
**Design decisions confirmed:** JSON snapshot storage (portable), full detail + auto-derived aggregates, trend sections embedded per page

---

## 1. Objective & Scope

Transform the dashboard from a **point-in-time snapshot tool** into an **adoption governance and licence optimisation platform** by adding:

1. **Historical trend analysis** — save monthly snapshots, load multiple, render trend charts inline on each existing page
2. **Dedicated Licence Reclaim workflow** — enterprise-grade reclaim management with action tracking, aging, batching, and executive report generation

**Success criteria:**
- Historical trend reporting across 6 categories
- Month-on-month KPI delta tracking with visual indicators
- Dedicated Licence Reclaim page with action states
- PDF + Markdown executive reports incorporating trends
- Actionable optimisation recommendations from delta analysis
- Enterprise-grade visualisations (sparklines, delta arrows, trend lines)
- **Zero regression** of existing functionality (additive-only patches)

**Non-scope (explicitly excluded):**
- Multi-user / RBAC / audit logging — single-HTML-file architecture cannot support these
- Real-time data ingestion — remains file-upload driven
- Database backends — snapshots stored as user-managed JSON files
- Chart animations beyond CSS transitions

---

## 2. Updated Navigation Structure

**Current v6.0 nav has 15 items in 4 groups.** v8 adds 3 new items in 2 new groups:

```
COPILOT ANALYTICS
├── Overview                    [trend section added]
├── Consumption                 [trend section added]
├── User Directory
│
├── USAGE & PRODUCT
│   ├── App Adoption            [trend section added]
│   ├── Prompts                 [trend section added]
│   ├── Copilot Actions (Viva)
│   └── Product Heatmap (Viva)
│
├── ENGAGEMENT
│   ├── Meetings & Teams
│   ├── Retention               [trend section added]
│   ├── Champions               [trend section added]
│   ├── Copilot Agents
│   └── Value Calculator
│
├── ORG & READINESS
│   ├── Readiness
│   ├── Org Breakdown           [trend section added]
│   └── Focus Group
│
├── ⭐ NEW: TRENDS & HISTORY
│   ├── Trend Overview          [NEW page — all-in-one dashboard]
│   └── Snapshot Manager        [NEW page — save/load/manage snapshots]
│
└── ⭐ NEW: OPTIMISATION
    └── Licence Reclaim         [NEW page — dedicated reclaim workflow]
```

**Rationale for the new pages:**
- **Trend Overview** = executive-level cross-metric summary (single page for MRR / SteerCo use)
- **Snapshot Manager** = operational admin (loading, deleting, exporting snapshots)
- **Licence Reclaim** = separate from Readiness because it's action-oriented, not diagnostic

Existing pages get **compact inline trend sections** at the top (below KPIs, above main charts). These render only when 2+ snapshots are loaded — invisible until then, no regression.

---

## 3. New Data Model

### 3.1 Snapshot JSON schema

Every snapshot is a self-contained JSON file. File naming convention:

```
Snapshot_YYYY-MM_<optional-label>.json
```

**Structure:**

```json
{
  "schemaVersion": "1.0",
  "meta": {
    "reportDate": "2026-07-31",
    "reportingPeriod": 30,
    "snapshotDate": "2026-07-31T14:30:00Z",
    "dashboardVersion": "8",
    "sourceFilesLoaded": ["active", "detail", "ready", "viva", "agent", "da", "du", "vip"],
    "userCount": 23824,
    "vivaRowCount": 9309,
    "cohortFilter": "all",
    "label": "July 2026 monthly"
  },
  "kpis": {
    "total": 23824,
    "active": 1481,
    "churned": 0,
    "lost": 0,
    "never": 17,
    "totalPrompts": 221186,
    "avgPromptsActive": 149,
    "champions": 725,
    "power": 338,
    "regular": 349,
    "light": 69,
    "inactive": 17,
    "vivaTotalActions": 57600,
    "hasLicenceData": true,
    "licUsers": 1498,
    "licActive": 1481,
    "licInactive": 17,
    "unlicActive": 0,
    "recoveryTarget": 17,
    "recoverableCost": 6120,
    "utilisationPct": 99
  },
  "apps": {
    "teams":   { "users": 1415, "actions": 14100, "avgDaysAgo": 6 },
    "outlook": { "users": 1368, "actions": 8800,  "avgDaysAgo": 8 },
    "word":    { "users": 972,  "actions": 1700,  "avgDaysAgo": 16 },
    "excel":   { "users": 844,  "actions": 209,   "avgDaysAgo": 16 },
    "ppt":     { "users": 750,  "actions": 146,   "avgDaysAgo": 21 },
    "onenote": { "users": 0,    "actions": 0,     "avgDaysAgo": null }
  },
  "organisations": {
    "Field Operations":              { "total": 3800, "active": 210, "prompts": 12400, "vivaActions": 3200 },
    "Ground Operations":       { "total": 1200, "active": 85,  "prompts": 4300,  "vivaActions": 1100 },
    "Technology":              { "total": 850,  "active": 720, "prompts": 89000, "vivaActions": 28000 },
    "...":                     { }
  },
  "themes": {
    "meeting":      { "total": 6500, "pctContribution": 82.3 },
    "email":        { "total": 1200, "pctContribution": 15.3 },
    "document":     { "total": 193,  "pctContribution": 2.4  },
    "presentation": { "total": 0,    "pctContribution": 0.0  },
    "data":         { "total": 0,    "pctContribution": 0.0  }
  },
  "agents": {
    "totalAgents": 5,
    "activeAgents": 4,
    "totalUsersLicensed": 36,
    "totalUsersUnlicensed": 8,
    "totalResponses": 633
  },
  "recovery": {
    "targetCount": 17,
    "recoverableAnnualCost": 6120,
    "byOrg": {
      "Field Operations": 5,
      "Ground Operations": 3,
      "Technology": 2
    }
  },
  "userSample": [
    /* Top 100 champions + all recovery-target users — for detailed comparison */
    {
      "upn": "user@example.com",
      "displayName": "Full Name",
      "cohort": "premium",
      "status": "active",
      "prompts": 145,
      "activeDays": 15,
      "hasLicence": true,
      "isChampion": true,
      "vivaOrg": "Field Operations"
    }
  ]
}
```

**Design rationale:**
- **KPIs stored explicitly** (not derived) — future dashboard versions can change how they're calculated without breaking historical snapshots
- **Full detail via `userSample`** — kept intentionally small (~100-500 users) rather than every user (24K users would push a JSON to ~5MB per snapshot). Champions + recovery targets are the users that matter for delta analysis
- **Aggregates auto-derived** during snapshot **save** (frozen at that point in time), not during trend rendering (which would need to re-run every load)
- **`schemaVersion` field** — enables forward compatibility as we add fields

### 3.2 Runtime state (browser memory)

```javascript
// Loaded snapshots (chronologically sorted, oldest first)
let SNAPSHOTS = [];  // [{ meta, kpis, apps, organisations, themes, agents, recovery, userSample }, ...]

// Snapshot-based trend data (derived on load)
let TREND_DATA = {
  months: [],           // ["2026-05", "2026-06", "2026-07"]
  kpis: { active: [], adoptionRate: [], prompts: [], vivaActions: [], ... },
  apps: { teams: [], outlook: [], word: [], excel: [], ppt: [] },
  orgs: { /* per-org time series */ }
};

// Licence Reclaim state
let RECLAIM_ACTIONS = {};  // upn -> { state, notes, assignee, dueDate, createdAt, updatedAt }
                           // Persisted in the CURRENT snapshot's JSON when saved
```

### 3.3 Licence Reclaim state machine

Each candidate user for reclaim has a state:

```
     ┌──────────────┐
     │ 🔴 IDENTIFIED│  ← default when detected as recovery target
     └───────┬──────┘
             ▼
     ┌──────────────┐
     │ 🟡 CONTACTED │  ← DWP has reached out to user
     └───────┬──────┘
             ▼
     ┌──────────────┐
     │ 🔵 GRACE     │  ← 14-day grace period given
     └───────┬──────┘
             ▼
        ┌────┴────┐
        ▼         ▼
   ┌────────┐ ┌─────────┐
   │🟢 SAVED│ │🟣 RECLAIM│  ← user activated → licence stays / no response → reclaimed
   └────────┘ └─────────┘
```

Each state transition timestamped. Actions are per-UPN. Persisted in snapshot JSON so they survive save/load.

---

## 4. UI Wireframes

### 4.1 Snapshot Manager page (NEW)

```
┌────────────────────────────────────────────────────────────────────────┐
│  Snapshot Manager                                                        │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  📸 Save Current Snapshot                                          │  │
│  │  ─────────────────────────────────────────────────────────────    │  │
│  │  Label (optional): [__________________________________]            │  │
│  │  Filename:  Snapshot_2026-07_july-monthly.json                    │  │
│  │  Reporting period: 30 days ending 2026-07-27                      │  │
│  │  Contains: 23,824 users, 5 agents, KPIs, top orgs, sample cohort  │  │
│  │                                                                    │  │
│  │  [ 💾 Download Snapshot JSON ]                                     │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  📂 Load Historical Snapshots                                      │  │
│  │  ─────────────────────────────────────────────────────────────    │  │
│  │  [ Select folder ]  or  [ Choose files ]  (multi-select supported)│  │
│  │                                                                    │  │
│  │  Loaded snapshots (3):                                             │  │
│  │  ┌────────────────────────────────────────────────────────────┐  │  │
│  │  │  2026-05  •  May 2026 monthly       •  22,140 users  •  🗑  │  │  │
│  │  │  2026-06  •  June 2026 monthly      •  23,120 users  •  🗑  │  │  │
│  │  │  2026-07  •  July 2026 monthly (⚡)  •  23,824 users  •  🗑  │  │  │
│  │  └────────────────────────────────────────────────────────────┘  │  │
│  │  ⚡ = current live data (matches Snapshot Manager save)            │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  ⚠️ Snapshot Health                                                │  │
│  │  Two snapshots detected with overlapping periods                   │  │
│  │  Recommended: one snapshot per calendar month                      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Trend Overview page (NEW)

```
┌────────────────────────────────────────────────────────────────────────┐
│  Trend Overview   —  3 snapshots loaded  •  May–Jul 2026                │
│                                                                          │
│  ┌─────────┬─────────┬─────────┬─────────┐                             │
│  │ ACTIVE  │ CHURN   │ RECOVER │ ADOPT % │  Big-number KPIs           │
│  │ 1,481   │  +47    │   17    │  99%    │  with delta arrows          │
│  │ ▲ +2.4% │ ▼ -12%  │ ▼ -8    │ ▲ +1.2% │                             │
│  └─────────┴─────────┴─────────┴─────────┘                             │
│                                                                          │
│  ADOPTION TREND                    │  CONSUMPTION TREND                   │
│  ┌───────────────────────────┐    │  ┌────────────────────────────┐    │
│  │       ●───●───●            │    │  │                        ▲    │    │
│  │      ●─────●─────●         │    │  │           ▲──▲              │    │
│  │  Active Users              │    │  │        ▲                     │    │
│  │  Adoption %                │    │  │  Prompts   Viva Actions      │    │
│  │  Premium Utilisation %     │    │  │                              │    │
│  └───────────────────────────┘    │  └────────────────────────────┘    │
│                                                                          │
│  CHAMPION GROWTH                   │  RETENTION TREND                     │
│  [stacked bars May/Jun/Jul]        │  [stacked bars: Active/Churn/Lost]   │
│                                                                          │
│  APPLICATION ADOPTION TREND        │  ORG GROWTH LEADERBOARD              │
│  [multi-line per app]              │  [top 5 orgs with delta %]           │
└────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Trend sections embedded in existing pages

Each existing page (Overview / Consumption / App Adoption / Prompts / Retention / Champions / Org Breakdown) gets a **compact trend strip** at the top when 2+ snapshots are loaded:

```
┌──────────────────────────────────────────────────────────────────────┐
│  📈 3-month trend: Adoption Rate                                       │
│    May 2026  ●─────●─────●  Jul 2026    ▲ +1.2% vs prior month        │
│    98%       98%   99%                                                 │
└──────────────────────────────────────────────────────────────────────┘
```

Renders zero when < 2 snapshots (invisible = no regression).

### 4.4 Licence Reclaim page (NEW)

```
┌────────────────────────────────────────────────────────────────────────┐
│  Licence Reclaim   —  17 candidates identified  •  £6,120 recoverable   │
│                                                                          │
│  ┌─────────┬─────────┬─────────┬─────────┬─────────┐                   │
│  │IDENTIFIED│CONTACTED│  GRACE  │  SAVED  │RECLAIMED│                   │
│  │   12    │    3    │    2    │    0    │    0    │                   │
│  └─────────┴─────────┴─────────┴─────────┴─────────┘                   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  🎯 Recommended Batch Actions                                      │  │
│  │  ─────────────────────────────────────────────────────────────    │  │
│  │  • Send onboarding email to 12 IDENTIFIED users                    │  │
│  │  • Follow up with 3 CONTACTED users (14+ days elapsed)             │  │
│  │  • Transition 0 GRACE users to next state (grace period expired)   │  │
│  │                                                                    │  │
│  │  [ Execute batch ▼ ]  [ Export outreach list CSV ]                 │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Reclaim Candidates                                                │  │
│  │  Name  •  Org  •  Prompts  •  Days Inactive  •  Cohort  •  State   │  │
│  │  ─────────────────────────────────────────────────────────────    │  │
│  │  Jane Smith  •  Field Operations  •  0  •  62  •  Premium  •  🔴 Identif │  │
│  │  [Action ▼]  [Notes ▼]  [Assignee: ______]  [Due date: ______]     │  │
│  │  ...                                                                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  💰 Financial Impact                                                     │
│  ┌────────────┬────────────┬────────────┐                              │
│  │ IDENTIFIED │  IN-FLIGHT │  RECLAIMED  │                              │
│  │  £4,320    │   £1,800   │     £0      │                              │
│  └────────────┴────────────┴────────────┘                              │
│                                                                          │
│  📈 Reclaim Progress (requires 2+ snapshots)                            │
│  [line chart: Identified count, Reclaimed count, over months]           │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Export Schema

Three new export formats added to the Export dropdown:

### 5.1 Snapshot JSON (schema above, section 3.1)

Filename: `Snapshot_YYYY-MM_<label>.json`
Trigger: Snapshot Manager → Save button (or Export menu → Snapshot)

### 5.2 Trend Report (Markdown)

Filename: `Copilot_Trend_Report_<startMonth>_to_<endMonth>.md`

Structure:

```markdown
# Copilot Adoption Trend Report
**Period covered:** May 2026 – July 2026 (3 snapshots)
**Report generated:** 2026-07-30

## Executive Summary
[auto-generated 3-4 sentence narrative]

## Adoption Trend
| Metric | May | Jun | Jul | Δ 3-month |
|---|---:|---:|---:|---:|
| Active users | 1,301 | 1,412 | 1,481 | +13.8% |
| Adoption rate | 96% | 97% | 99% | +3.1 pp |
| Premium utilisation | 87% | 94% | 99% | +12 pp |

## Consumption Trend
[table + narrative]

## Application Adoption Trend
[per-app table]

## Champion Growth
[cohort movement table]

## Retention Signals
[Active/Churned/Lost/Never over time]

## Top Organisations by Growth
[org leaderboard]

## Licence Reclaim Progress
[if reclaim active]

## Recommended Actions
[auto-generated from delta analysis]
```

### 5.3 Reclaim Action Plan (Markdown + CSV)

Filenames:
- `Copilot_Reclaim_Plan_YYYY-MM-DD.md` — executive summary
- `Copilot_Reclaim_Outreach_YYYY-MM-DD.csv` — actionable user list for adoption team

CSV columns:
```
UPN, DisplayName, Organisation, ReclaimState, DaysInactive,
LastPromptDate, HasLicence, AnnualCost, Assignee, DueDate, Notes,
RecommendedAction
```

---

## 6. Required JavaScript Functions

**All new — additive to existing codebase. No existing function modified except `renderAll()` (add 3 lines) and existing render functions (add `renderTrendStrip('page-id')` at top).**

### 8 Snapshot lifecycle

```javascript
// Build a snapshot from current live state
function buildCurrentSnapshot(label='') { /* returns snapshot object */ }

// Export current state as JSON download
function saveSnapshotJSON(label='') { /* triggers download */ }

// Handle uploaded snapshot files (single or folder)
async function loadSnapshotFiles(fileList) { /* parses, validates, adds to SNAPSHOTS */ }

// Validate snapshot JSON against schema
function validateSnapshot(obj) { /* returns { valid, errors, warnings } */ }

// Sort SNAPSHOTS by report date, dedupe
function normaliseSnapshots() { /* sorts + dedupes SNAPSHOTS */ }

// Remove a snapshot from memory
function deleteSnapshot(reportDate) { /* removes and re-renders */ }
```

### 6.2 Trend data derivation

```javascript
// Build TREND_DATA object from SNAPSHOTS
function buildTrendData() { /* populates TREND_DATA global */ }

// Calculate delta between two values with formatting
function calcDelta(current, previous, mode='absolute') {
  // returns { value, pct, arrow: '▲'|'▼'|'●', colour, formatted }
}

// Get sparkline SVG for a metric series
function sparkline(values, options={}) {
  // returns SVG string, small inline chart
}
```

### 6.3 Trend rendering

```javascript
// Render the compact trend strip embedded on existing pages
function renderTrendStrip(pageId) {
  // e.g. renderTrendStrip('overview')
  // Renders into #<pageId>-trend-strip (element added to each page)
  // No-op if SNAPSHOTS.length < 2
}

// Render the standalone Trend Overview page
function renderTrendOverview() { /* full page with all 6 chart categories */ }

// Individual trend chart renderers
function renderTrendAdoption(containerId) { }
function renderTrendConsumption(containerId) { }
function renderTrendChampions(containerId) { }
function renderTrendRetention(containerId) { }
function renderTrendApps(containerId) { }
function renderTrendOrgs(containerId) { }
```

### 6.4 Multi-line chart primitives

Existing dashboard uses `barH()` for bars. We need line charts for trends. Add:

```javascript
// Multi-series line chart (SVG)
function lineChart(series, options={}) {
  // series = [{label, values:[], colour}, ...]
  // returns SVG string
}

// Stacked bar chart for cohort movement over time
function stackedBar(labels, categories, colours) { /* returns SVG */ }
```

### 6.5 Licence Reclaim

```javascript
// Detect current reclaim candidates from MERGED
function detectReclaimCandidates() {
  // returns [{ upn, displayName, org, prompts, daysInactive, cohort, currentState }]
}

// State transition
function transitionReclaimState(upn, newState, notes='') { }

// Batch actions
function batchReclaimAction(upns, action) { }

// Render the Licence Reclaim page
function renderLicenceReclaim() { }

// Export reclaim outreach list
function exportReclaimOutreach() { /* CSV download */ }

// Export reclaim action plan (executive markdown)
function exportReclaimPlan() { /* Markdown download */ }
```

### 6.6 Trend report generation

```javascript
// Generate the trend report markdown
function generateTrendReport() { /* returns markdown string */ }
function exportTrendReport() { /* triggers download */ }
```

---

## 7. Implementation Plan

Split into **5 patches** applied sequentially. Each patch is testable independently.

### Patch 1 — Foundation (state, storage, no UI yet)
Size: ~60 lines
Risk: Very low (no rendering changes)
- Add `SNAPSHOTS`, `TREND_DATA`, `RECLAIM_ACTIONS` state variables
- Add `buildCurrentSnapshot()`, `saveSnapshotJSON()`, `loadSnapshotFiles()`, `validateSnapshot()`
- Add `calcDelta()` and `sparkline()` helpers
- Test: Save a snapshot → download works → JSON validates → reload the same file → SNAPSHOTS populated

### Patch 2 — Snapshot Manager page
Size: ~120 lines
Risk: Low (new page, doesn't touch existing)
- Add nav item + TITLE entry + page HTML
- Add `renderSnapshotManager()` function
- Add drag-drop or file-picker for multi-file snapshot load
- Wire delete button per snapshot
- Test: Save 3 snapshots → load them all → list renders → delete works

### Patch 3 — Trend Overview page + inline strips
Size: ~200 lines
Risk: Medium (touches existing render functions to add strip)
- Add `TRENDS & HISTORY` nav group
- Add Trend Overview page HTML
- Add `renderTrendOverview()` with all 6 chart categories
- Add `<div id="{page}-trend-strip">` to each existing page (top of content area)
- Add `renderTrendStrip('overview')` etc calls into existing render functions (single-line additions)
- Add multi-line chart primitive `lineChart()`
- Test: Load 3 snapshots → Trend Overview shows all charts → strips appear on Overview, Consumption, App Adoption, Prompts, Retention, Champions, Org Breakdown

### Patch 4 — Licence Reclaim page
Size: ~250 lines
Risk: Medium (new page + state machine + persistence into snapshots)
- Add `OPTIMISATION` nav group + Licence Reclaim page
- Add `RECLAIM_ACTIONS` state variable  
- Add `detectReclaimCandidates()`, `transitionReclaimState()`, `batchReclaimAction()`
- Add reclaim UI with state cards, candidate table, batch actions
- Persist `RECLAIM_ACTIONS` into current snapshot's JSON on save
- Test: Identify candidates → transition states → batch actions → save snapshot → reload → state preserved

### Patch 5 — Executive reports (trend + reclaim MD)
Size: ~150 lines
Risk: Low (additive export functions)
- Add `generateTrendReport()` markdown builder
- Add `exportTrendReport()` download trigger
- Add `exportReclaimPlan()` and `exportReclaimOutreach()`
- Add 3 new entries in Export dropdown menu
- Extend existing `exportExecutiveMD()` to include trend section if snapshots loaded
- Test: Trend report renders with 3-month data → reclaim plan lists all candidates with states

**Estimated total code:** ~780 lines added, 3-4 existing lines modified
**Estimated file size after:** ~305KB (from current 254KB)
**Zero regression risk:** All patches are additive except three single-line calls in existing render functions

---

## 8. Testing checklist

Before shipping v8:

- [ ] Load all 8 file types in current session → save snapshot → JSON downloads
- [ ] Reload dashboard fresh → load same snapshot JSON → SNAPSHOTS populated, no errors
- [ ] Load 3+ snapshots → Trend Overview page renders all 6 chart categories
- [ ] Trend strips appear on Overview / Consumption / App Adoption / Prompts / Retention / Champions / Org Breakdown
- [ ] Trend strips do NOT appear when only 1 snapshot loaded (or none)
- [ ] Existing pages render identically to v6.0 when no snapshots loaded (regression check)
- [ ] Licence Reclaim page identifies candidates from current MERGED
- [ ] State transitions persist through snapshot save/reload
- [ ] Export trend report → Markdown downloads and renders correctly
- [ ] Export reclaim outreach CSV → opens cleanly in Excel with BOM
- [ ] PDF export includes trend strips when snapshots loaded
- [ ] Executive Brief markdown includes trend delta paragraph when snapshots loaded

---

## 9. Decisions locked in this document

| Decision | Choice | Rationale |
|---|---|---|
| Snapshot storage | JSON file save/load only | Portable, works from any folder, no localStorage cap |
| Snapshot content | Full detail + auto-derived aggregates | Aggregates for fast trends, sample users for delta |
| Trend chart location | Inline on existing pages + dedicated Trend Overview | Executive gets summary, operators get in-context |
| State machine | 5-state (Identified/Contacted/Grace/Saved/Reclaimed) | Matches typical adoption programme workflow |
| Persistence of reclaim state | Inside snapshot JSON | User-managed, portable, no browser lock-in |
| Chart type for trends | SVG lineChart (new primitive) | Sharper than canvas, editable, PDF-friendly |
| Change to existing code | Additive-only + 3 single-line render calls | Zero-regression discipline |

---

## 10. Ready to build?

Once you confirm this design, I'll ship **Patch 1** in the next message and progress through 2 → 5 across subsequent turns. Each patch is testable in isolation; you can pause between any of them.

If you want to change any decision above (nav structure, storage approach, state machine, chart type) — this is the moment.
