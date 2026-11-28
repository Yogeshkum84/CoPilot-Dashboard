# M365 Copilot Adoption Dashboard — Data Export Guide

> How to export all source files from Microsoft 365 Admin Centre and Viva Insights, prepare your Focus Group user list, add Entra ID user attributes, and manage the monthly snapshot + licence reclaim workflow. Current release: **v20.2**.

---

## Contents

1. [What files does the dashboard need?](#1-what-files-does-the-dashboard-need)
2. [Export from M365 Admin Centre](#2-export-from-m365-admin-centre)
   - [2.1 Active User Report](#21-active-user-report-recommended)
   - [2.2 User Details Report](#22-user-details-report)
   - [2.3 Readiness Report](#23-readiness-report)
   - [2.4 Copilot Agent Activity Report](#24-copilot-agent-activity-report)
   - [2.5 Declarative Agents — Agent Summary](#25-declarative-agents--agent-summary)
   - [2.6 Declarative Agents — Creator Detail](#26-declarative-agents--creator-detail)
   - [2.7 Entra ID users (department, job title, manager)](#27-entra-id-users-department-job-title-manager)
3. [Export from Viva Insights](#3-export-from-viva-insights)
4. [Prepare your VIP User List](#4-prepare-your-vip-user-list)
5. [Understanding licence counts in the dashboard](#5-understanding-licence-counts-in-the-dashboard)
6. [Loading files into the dashboard](#6-loading-files-into-the-dashboard)
7. [Monthly snapshot workflow](#7-monthly-snapshot-workflow)
8. [Licence Reclaim workflow](#8-licence-reclaim-workflow)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. What files does the dashboard need?

| # | File | Source | Required? | What it unlocks |
|---|---|---|---|---|
| 1 | **Active User Report** | M365 Admin Centre | Recommended | Overview, User Directory, App Adoption, Prompts, Retention, Champions |
| 2 | **User Details Report** | M365 Admin Centre | Optional | Viva join via User GUID; additional per-app last-activity dates |
| 3 | **Readiness Report** | M365 Admin Centre | Optional | Readiness page — **only confirmed source of licence assignment status** |
| 4 | **Copilot Agent Activity** | M365 Admin Centre | Optional | Agents page — deployed agents and per-agent active user counts |
| 5 | **Declarative Agents — Agent Summary** | M365 Admin Centre | Optional | Agents page — real agent names, creator type, licensed vs unlicensed users, response counts |
| 6 | **Declarative Agents — Creator Detail** | M365 Admin Centre | Optional | Agents page — who created each agent (owner UPN), grouped response totals |
| 7 | **Viva Insights Export** | Viva Insights Admin | Optional | Copilot Actions, Product Heatmap, Meetings & Teams, deep org analytics |
| 8 | **VIP User List** | Your own Excel/CSV | Optional | VIP Analysis page — named user consumption and licence planning |
| 9 | **Entra ID users** | Entra admin centre / PowerShell | Optional, strongly recommended | Department and job title on every page, Personas, Licence Optimisation and Allocation, disabled-account auto-reclaim, manager roll-ups |

> **Licence note:** The Active User Report does not contain a licence assignment column. The only confirmed source of licence status is the **Readiness Report** (`Has Copilot license assigned = TRUE/FALSE`). See [Section 5](#5-understanding-licence-counts-in-the-dashboard) for what this means for the dashboard's user counts.

You can load any combination. The dashboard auto-detects file types from column headers and adapts to whatever is provided.

---

## 2. Export from M365 Admin Centre

**Who can do this:** Global Admin, Reports Reader, or Usage Summary Reports Reader role.

**Starting point:** [admin.microsoft.com](https://admin.microsoft.com) → **Reports** → **Microsoft 365** → **Copilot**

> **Privacy settings:** If your tenant has user-level reporting anonymised, exports will show GUIDs instead of names. To fix this: Admin Centre → **Settings** → **Org settings** → **Services** → **Reports** → uncheck *"Display concealed user, group, and site names in all reports"*.

---

### 2.1 Active User Report *(recommended)*

The primary file. Contains every user who appeared in the Copilot reporting period — their name, email, prompt counts, active usage days, and last date they used each Copilot surface including Copilot Agents.

> **Licence note:** This file does **not** include a `Has Copilot license assigned` column. Users appear because they submitted prompts or had Copilot enabled during the period — not because they hold a current confirmed licence. Users without a paid licence can appear here if they used unlicensed Copilot Chat (web). Load the Readiness Report for confirmed licence status.

**Steps:**

1. Go to **Reports** → **Microsoft 365** → **Copilot**
2. Click the **Active users** tab
3. Set the date range — choose **Last 30 days** for a standard monthly view
4. Click **Export** (top-right of the table)
5. Save the file:
   ```
   CopilotActivityUserDetailV4_6_3_2026 6_22_33 AM.csv
   ```

**Key columns:**

| Column | Description |
|---|---|
| `Report Refresh Date` | Date the report was generated (DD/MM/YYYY) |
| `User Principal Name` | User's email / UPN — primary join key across all files |
| `Display Name` | Full name as shown in Microsoft 365 |
| `Last Activity Date` | Most recent date any Copilot activity was recorded |
| `Report Period` | Number of days covered (typically 30) |
| `Prompts submitted for All Apps` | Total prompts across all Copilot surfaces |
| `Prompts submitted for Copilot Chat (work)` | Work-mode chat prompts only |
| `Prompts submitted for Copilot Chat (web)` | Web-mode chat prompts only |
| `Active Usage Days for All Apps` | Number of distinct days the user was active |
| `Last activity date of Teams Copilot (UTC)` | Last Teams Copilot use |
| `Last activity date of Word Copilot (UTC)` | Last Word Copilot use |
| `Last activity date of Excel Copilot (UTC)` | Last Excel Copilot use |
| `Last activity date of PowerPoint Copilot (UTC)` | Last PowerPoint Copilot use |
| `Last activity date of Outlook Copilot (UTC)` | Last Outlook Copilot use |
| `Last activity date of OneNote Copilot (UTC)` | Last OneNote Copilot use |
| `Last activity date of Loop Copilot (UTC)` | Last Loop Copilot use |
| `Last activity date of Microsoft 365 Copilot (app) (UTC)` | Last M365 Copilot app use |
| `Last activity date of Copilot Chat (work) (UTC)` | Last work-mode chat use |
| `Last activity date of Copilot Chat (web) (UTC)` | Last web-mode chat use |
| `Last activity date of Edge (UTC)` | Last Edge Copilot use |
| `Last activity date of Copilot Agent (UTC)` | **Last interaction with any Copilot Agent** — populates the Agents page user table |

---

### 2.2 User Details Report

Exported from the EDP (Enterprise Data Platform) reporting pipeline. Provides the internal `User guid` (AAD Object ID) used as the primary join key between Admin Centre data and Viva Insights PersonIds. Also includes `Copilot.cloud.microsoft` last-activity which the Active User Report does not.

> **Licence note:** No licence column in this file. Same pipeline as the Active User Report — no licence status is available here.

**Steps:**

1. Go to **Reports** → **Microsoft 365** → **Copilot**
2. Click the **User details** tab (may be labelled **EDP Activity** in some tenants)
3. Click **Export**
4. Save the file:
   ```
   CopilotEDPActivityUserDetailV3_6_3_2026 6_22_33 AM.csv
   ```

**Key columns:**

| Column | Description |
|---|---|
| `Report refresh date` | DD/MM/YYYY |
| `User guid` | Internal AAD Object ID — **primary Viva Insights join key** |
| `User principal name` | UPN / email |
| `Display name` | Full name |
| `Report period` | Days covered |
| `Prompts submitted` | Total prompts |
| `Active usage days` | Days active |
| `Last activity date` | Most recent activity |
| `Last activity date of Microsoft 365 Copilot (app) (UTC)` | M365 Copilot app last use |
| `Last activity date of Word (UTC)` | Per-app last dates |
| `Last activity date of Excel (UTC)` | Per-app last dates |
| `Last activity date of PowerPoint (UTC)` | Per-app last dates |
| `Last activity date of OneNote (UTC)` | Per-app last dates |
| `Last activity date of Edge (UTC)` | Per-app last dates |
| `Last activity date of Teams (UTC)` | Per-app last dates |
| `Last activity date of Outlook (UTC)` | Per-app last dates |
| `Last activity date of Copilot.cloud.microsoft (UTC)` | Copilot.com last use |

---

### 2.3 Readiness Report

The **only confirmed source** of Copilot licence assignment status. Shows whether each user has a licence and whether the technical prerequisites for Copilot are met.

> **Why this matters:** Without this file the dashboard counts users from the Active User Report as the overall population, which is a prompt-activity proxy — not a confirmed licence count. Loading both together gives accurate licence-based adoption rates. See [Section 5](#5-understanding-licence-counts-in-the-dashboard).

**Steps:**

1. Go to **Reports** → **Microsoft 365** → **Copilot**
2. Click the **Readiness** tab
3. Click **Export**
4. Save the file:
   ```
   CopilotReadinessActivityUserDetail_6_3_2026 6_23_14 AM.csv
   ```

**Key columns:**

| Column | Values | Description |
|---|---|---|
| `Report Refresh Date` | DD/MM/YYYY | Date generated |
| `User Principal Name` | email | UPN — matched against other files |
| `Has Copilot license assigned` | TRUE / FALSE | **Only confirmed licence status field across all exports** |
| `Report Period` | number | Days covered |
| `Uses eligible update channel` | TRUE / FALSE | Device on Current Channel or Monthly Enterprise Channel |
| `Uses Teams meetings` | TRUE / FALSE | User attends or hosts Teams meetings |
| `Uses Teams chat` | TRUE / FALSE | User sends messages in Teams |
| `Uses Outlook email` | TRUE / FALSE | User is active in Outlook |
| `Uses Office docs` | TRUE / FALSE | User works with Word, Excel, or PowerPoint |

> **Common blocker:** `Has Copilot license assigned = TRUE` but `Uses eligible update channel = FALSE` means the user has a licence but will not see Copilot in desktop Office apps until their device is moved to Current Channel or Monthly Enterprise Channel.

---

### 2.4 Copilot Agent Activity Report

Shows activity for all Copilot Agents deployed in your tenant — one row per agent. Provides active user counts and last activity dates, but **App Name is often blank** for custom or unlisted agents. Load the Declarative Agents files (Sections 2.5 and 2.6) alongside this file to get real names and creator detail.

**Steps:**

1. Go to **Reports** → **Microsoft 365** → **Copilot**
2. Click the **Agent activity** tab (may appear as **Copilot agents** depending on tenant version)
3. Set the date range
4. Click **Export**
5. Save the file:
   ```
   CopilotAgentActivityAgentDetailV2_6_3_2026 6_23_14 AM.csv
   ```

**Key columns:**

| Column | Description |
|---|---|
| `Report Refresh Date` | DD/MM/YYYY |
| `App Id` | Unique agent identifier (GUID format) — join key with Declarative Agent files |
| `App Name` | Friendly name — often blank for custom/unlisted agents |
| `Last Activity Date` | Most recent date a user interacted with this agent |
| `Report Period` | Days covered |
| `Active Users` | Distinct users who used this agent during the period (combined licensed + unlicensed) |
| `External App Id` | Third-party or Copilot Studio reference ID, if set |

> **App Name blank?** Custom agents created via Copilot Studio or unlisted agents typically have no App Name here. Load the `DeclarativeAgents_Agents` file (Section 2.5) to fill in real names.

---

### 2.5 Declarative Agents — Agent Summary

Provides real agent names, creator type, and — critically — a split between **licensed** and **unlicensed** active users that the Agent Activity Report does not include. This is the file that resolves blank App Names and tells you whether agents are being used by licensed Copilot users or by unlicensed users via free-tier access.

**Steps:**

1. Go to **Reports** → **Microsoft 365** → **Copilot**
2. Click the **Agent activity** tab
3. Look for the **Declarative agents** sub-tab or secondary export option
4. Click **Export**
5. Save the file:
   ```
   DeclarativeAgents_Agents_30_2026-06-03T06-23-59.csv
   ```

**Key columns:**

| Column | Description |
|---|---|
| `Agent ID` | Unique agent identifier — **join key to the Agent Activity Report** (note: format `T_<guid>` differs from the `App Id` format in the Agent Activity Report; the dashboard handles both) |
| `Agent name` | Real friendly name of the agent (e.g. `Copy Assistant`, `Regulatory Agent`) |
| `Creator type` | How the agent was created — e.g. `User-created agent`, `Microsoft-created agent` |
| `Active users (licensed)` | Users with a Copilot licence who used this agent |
| `Active users (unlicensed)` | Users without a Copilot licence who used this agent via free-tier access |
| `Responses sent to users` | Total responses the agent sent to all users during the period |
| `Last activity date (UTC)` | Most recent interaction with this agent |

**Sample row:**

```
Agent ID                                    Agent name      Creator type          Licensed  Unlicensed  Responses  Last activity
T_bf1d3a78-7bb7-6207-9520-d57979711c10     Copy Assistant  User-created agent    1         1           101        02-Jun-26
```

> **Why this matters:** The licensed vs unlicensed split tells you whether adoption is happening within your paid Copilot seat allocation or whether users are accessing agents through the free Copilot Chat tier. This affects licence planning — if a heavily-used agent has mostly unlicensed users, it may be a case for converting those users to paid licences.

---

### 2.6 Declarative Agents — Creator Detail

Shows per-agent creator ownership — which user (by UPN) created each agent, how many responses their agent has sent, and when it was last used. Loading this file alongside the Agent Summary populates the **Agents grouped by creator** section of the dashboard, showing who in your organisation is building agents and how much usage those agents generate.

**Steps:**

1. Go to **Reports** → **Microsoft 365** → **Copilot**
2. Click the **Agent activity** tab
3. Look for the **Declarative agents users** or **Agent creators** sub-tab / secondary export option
4. Click **Export**
5. Save the file:
   ```
   DeclarativeAgents_Users_agents_30_2026-06-03T06-24-10.csv
   ```

**Key columns:**

| Column | Description |
|---|---|
| `Agent ID` | Unique agent identifier — join key to Agent Summary and Agent Activity files |
| `Agent name` | Friendly name of the agent |
| `Creator type` | How the agent was created |
| `Username` | **UPN of the person who created the agent** — matched against Admin Centre users to show Display Name |
| `Responses sent to users` | Responses this creator's agent sent during the period |
| `Last activity date (UTC)` | Most recent interaction |

**Sample row:**

```
Agent ID                                    Agent name        Creator type          Username                 Responses  Last activity
T_1740f157-1592-6715-dec7-516cb882a162     Regulatory Agent  User-created agent    Marco.G@contoso.com      133        03-Jun-26
```

> **What the dashboard does with this:** Creator UPNs are matched against the users loaded from the Active User Report or User Details Report. Where a match is found, the creator's Display Name is shown instead of the raw UPN. The **Top creators by total responses** bar chart on the Agents page is built from this file.

---

### 2.7 Entra ID users (department, job title, manager)

Adds the organisational context the Copilot reports leave out. With it, every page can be filtered by department, disabled accounts holding a licence are flagged for immediate reclaim, and the Personas, Licence Optimisation and Licence Allocation pages use job titles and managers.

**Option A — Entra admin centre:** **Users** → **All users** → **Download users** → save the CSV.

**Option B — Microsoft Graph PowerShell** (adds manager UPN):

```powershell
Connect-MgGraph -Scopes "User.Read.All"
Get-MgUser -All -Property UserPrincipalName,DisplayName,Mail,Department,JobTitle,CompanyName,Country,OfficeLocation,EmployeeType,AccountEnabled,CreatedDateTime -ExpandProperty Manager |
  Select-Object UserPrincipalName,DisplayName,Mail,Department,JobTitle,CompanyName,Country,OfficeLocation,EmployeeType,AccountEnabled,CreatedDateTime,
    @{n='ManagerUPN';e={$_.Manager.AdditionalProperties.userPrincipalName}} |
  Export-Csv "EntraUsers_$(Get-Date -f yyyy-MM-dd).csv" -NoTypeInformation -Encoding UTF8
```

**Recognised columns** (any one name per row is enough; matching ignores case):

| Field | Accepted column names |
|---|---|
| UPN *(required)* | `UserPrincipalName`, `User principal name (UPN)`, `upn` |
| Department | `Department` |
| Job title | `JobTitle`, `Job title`, `Title` |
| Manager | `ManagerUPN`, `Manager UPN`, `ManagerUserPrincipalName`, `Manager` |
| Account enabled | `AccountEnabled`, `Account enabled` (`true/false`, `yes/no`, `1/0`) |
| Others | `DisplayName`, `Mail`, `CompanyName`, `Country`/`UsageLocation`, `OfficeLocation`, `EmployeeType`/`UserType`, `CreatedDateTime`, `Id`/`ObjectId` |

The file is detected when it has a UPN column plus at least one of Department, Job title or Manager. `.csv` and `.xlsx` are both accepted. Put a date in the file name (e.g. `EntraUsers_2026-11-27.csv`) and Data Health will warn when it is stale.

---

## 3. Export from Viva Insights

**Who can do this:** Insights Administrator or Global Admin.

Viva Insights provides 85 detailed Copilot metric columns — covering specific actions taken per app (summarise email, meeting recap, draft document, rewrite, Excel analysis, etc.), meeting hours recapped, Teams chat summaries, and returning-user retention signals.

> **Privacy note:** In most tenants Viva Insights anonymises user identities. The `PersonId` field is the first 128 bits of SHA-256(UPN) formatted as a UUID — e.g. `b136bcb1-86e6-3588-9035-e361c3bce346`. The dashboard computes this hash from Admin Centre UPNs and matches automatically. Match rate is shown in the sidebar after loading.

**Steps:**

1. Go to [insights.viva.office.com](https://insights.viva.office.com)
2. Click **Analyst** → **Analysis** in the left navigation
3. Click **New analysis** → select **Copilot metrics**
   *(Alternative: **Data exports** → **Copilot dashboard metrics** if pre-configured by your admin)*
4. Set the date range — use the same period as your Admin Centre exports
5. Click **Run** and wait for the analysis to complete
6. Click **Download**:
   ```
   Copilot_dashboard_metric_Mar27_2026_1503Hours.csv
   ```

> **Alternative:** Ask your Viva Insights Administrator to go to **Admin** → **Privacy settings** → **Export** and schedule a Copilot metrics export to SharePoint, then share the downloaded file.

**Important format notes:**

- File is **tab-delimited**, not comma-delimited
- `MetricDate` is **DD/MM/YYYY** — e.g. `05/10/2025` = 5th October 2025
- `PersonId` is a UUID-format hash — do not try to decode it
- `Organization` (last column) is the Viva department/team name — used as the primary grouping field on the Org Breakdown and Product Heatmap pages

**Key metric columns (sample):**

| Column | Description |
|---|---|
| `PersonId` | Hashed user identity (SHA-256 UUID format) |
| `MetricDate` | Date of the metric row (DD/MM/YYYY) |
| `Total Copilot actions taken` | All Copilot actions combined |
| `Total Copilot active days` | Days active in any Copilot feature |
| `Copilot actions taken in Teams` | Teams-specific actions |
| `Copilot actions taken in Outlook` | Outlook-specific actions |
| `Copilot actions taken in Word` | Word-specific actions |
| `Copilot actions taken in Excel` | Excel-specific actions |
| `Copilot actions taken in Powerpoint` | PowerPoint-specific actions |
| `Summarize email thread actions taken using Copilot in Outlook` | Specific feature count |
| `Draft Word document actions taken using Copilot` | Specific feature count |
| `Intelligent recap actions taken` | Meeting recap count |
| `Meeting hours recapped by Copilot` | Hours of meetings recapped |
| `Meeting hours summarized by Copilot in Teams` | Hours summarised in Teams |
| `Returning Microsoft 365 Copilot user (most recent and prior 28 days)` | 1 = returned, 0 = did not |
| `Number of weeks active in Microsoft 365 Copilot (most recent 28 days)` | Engagement depth |
| `Organization` | Department or team name from Viva HR data |

---

## 4. Prepare your VIP User List

A named list of specific users — senior leaders, pilot cohort, high-priority personas — that you want to analyse separately and use for licence planning.

### File format

Create an **Excel (.xlsx)** or **CSV (.csv)** file:

| Column | Required? | Description | Example |
|---|---|---|---|
| `No.` | Yes | Row number | `1` |
| `Name` | Yes | Full name — used as fallback if no email | `Daniel Adams` |
| `Email` | **Strongly recommended** | Full UPN from M365 Admin Centre | `Daniel.Adams@contoso.com` |
| `Role` | Optional | Job title | `Director of Investor Relations` |
| `Group / Department` | Optional | Team or department — drives the group filter tabs on the VIP page | `Finance - Investor Relations` |
| `Comments` | Optional | Notes, grade, or band | `Exec` |

### Example

| No. | Name | Email | Role | Group / Department | Comments |
|---|---|---|---|---|---|
| 1 | Daniel Adams | Daniel.Adams@contoso.com | Director of Investor Relations | Finance | Exec |
| 2 | Sarah Patel | Sarah.Patel@contoso.com | Chief People Officer | HR & People | Exec |
| 3 | Alex Garcia | Alex.Garcia@contoso.com | Head of Technology | Technology | Senior |
| 4 | Sophie Jones | Sophie.Jones@contoso.com | Head of Investor Relations | Finance | Senior |

### Matching tips

- **Email column** is the most reliable — must match the UPN in Admin Centre exports (case-insensitive)
- **Name fallback** — if no email, matches by Display Name; must be exact (e.g. `Tom Reed` not `Thomas Reed`)
- **Header row required** — column positions are auto-detected from headers
- **First sheet only** for Excel files
- **Match diagnostics** — a colour-coded banner on the VIP page shows match results. Browser console (F12) shows detail: `VIP match: 15/19 | email:14 exactName:1 fuzzy:0 upn:0 unmatched:4`

### Licence planning recommendations

The VIP page provides a per-user licence recommendation:

| Recommendation | Criteria | Action |
|---|---|---|
| ✅ **Keep licence** | 10+ prompts, Active or Churned status | Licence justified — user is getting value |
| ⚠️ **Onboard** | 1–9 prompts | Licensed but barely using — needs training or a champion pairing |
| ✗ **Assign / Not using** | 0 prompts or not found in data | Not yet licensed, or licensed but has never started |

> **Accuracy note:** Recommendations use prompt count from the Active User Report. For confirmed licence status per VIP user, load the Readiness Report and cross-reference `Has Copilot license assigned`.

---

## 5. Understanding licence counts in the dashboard

### What "licensed" means in each file

| File | Licence column? | What the user population represents |
|---|---|---|
| Active User Report | **No** | Everyone who submitted prompts or had Copilot activity — includes unlicensed Chat (web) users |
| User Details Report | **No** | Same reporting pipeline — no licence field |
| Readiness Report | **Yes** — `Has Copilot license assigned` | Users scanned for readiness — only confirmed licence source |
| Agent Activity Report | **No** — `Active Users` is combined | No licence split — load Declarative Agents file for split |
| Declarative Agents — Agent Summary | **Yes** — separate licensed / unlicensed columns | Per-agent licence split — most granular agent licence view |
| Viva Insights | **No** | Users with Copilot enabled days in the Viva HR dataset |

### How the dashboard calculates user counts

**Active User Report only:**
The total shown is the row count of the export — everyone in the Copilot reporting pipeline during the period. This is a good proxy for "assigned Copilot users" but may include a small number of unlicensed Chat users. Adoption rate = Active ÷ this total.

**Readiness Report also loaded:**
The Readiness page shows a confirmed count of `Has Copilot license assigned = TRUE`. Use this as your definitive licensed population. The Overview adoption rate still uses the Active User Report population — cross-reference Readiness figures for an exact picture.

**Recommended approach:**

1. Load both Active User Report and Readiness Report
2. Note **Has Licence** on the Readiness KPI cards — this is the true licensed user count
3. True adoption rate = Overview Active users ÷ Readiness Has Licence count
4. Any discrepancy = users in activity data without a current confirmed licence (pilot users, unlicensed chat, recently off-boarded)

### Unlicensed Copilot Chat usage

Microsoft allows users without a paid Copilot licence to use Copilot Chat (web) with some restrictions. These users appear in the Active User Report with `Prompts submitted for Copilot Chat (web)` values but show `Has Copilot license assigned = FALSE` in the Readiness Report. The dashboard segments them as **Active** based on activity — check the Readiness page to identify them.

### Agent licence split

The Agent Activity Report (`Active Users` column) combines licensed and unlicensed users into a single count. To see the split per agent, load the **Declarative Agents — Agent Summary** file, which provides separate `Active users (licensed)` and `Active users (unlicensed)` columns. This is shown on the Agents page tiles and creator table.

---

## 6. Loading files into the dashboard

1. Open `Copilot_Adoption_Dashboard_v20.2.html` in Chrome, Edge, or Firefox
2. Drop or click each file slot on the upload screen:

   | Slot | Colour | File |
   |---|---|---|
   | Top-left | Blue | Active User Report |
   | Top-centre | Blue | User Details Report |
   | Top-right | Blue | Readiness Report |
   | Purple | Purple | Viva Insights Export |
   | Gold | Gold | VIP / Named User List (.xlsx or .csv) |
   | Agent Activity | Grey | Copilot Agent Activity Report |
   | Agent Summary | Grey | Declarative Agents — Agent Summary |
   | Agent Creators | Grey | Declarative Agents — Creator Detail |
   | Entra ID | Blue outline | Entra ID users export (.csv or .xlsx) |

3. Each slot shows a green tick and row count on successful load. File type is auto-detected from column headers — drop in any order.
4. Click **Load Dashboard** — Viva join runs automatically (a few seconds for large files)
5. Sidebar shows Viva match rate, VIP count, and agent counts

> **All processing is local.** Nothing is sent to any server. The dashboard works fully offline once the HTML file is open; `.xlsx` files need `xlsx.full.min.js` next to the HTML (or the CDN fallback). Some settings and Licence Allocation nominations are remembered in the browser's local storage — see the README's privacy section.

### Recommended export cadence

| Report | Cadence | Notes |
|---|---|---|
| Active User Report | Monthly | Export at end of each reporting period |
| User Details Report | Monthly, same date | Export alongside Active User for consistent Viva join |
| Readiness Report | Monthly or quarterly | More useful when driving licence optimisation |
| Copilot Agent Activity | Monthly | Export alongside other reports |
| Declarative Agents — Agent Summary | Monthly | Same date as Agent Activity |
| Declarative Agents — Creator Detail | Monthly | Same date as Agent Activity |
| Viva Insights | Monthly | Use same date range as Admin Centre exports |
| VIP List | As-needed | Update when the named user list changes |

---

## 7. Monthly snapshot workflow

Snapshots turn the dashboard into an ongoing adoption governance platform via portable JSON snapshots. This section explains the monthly cadence.

### 7.1 Why snapshots?

The dashboard renders **point-in-time** data from your Admin Centre + Viva exports. To see **historical trends** (month-over-month adoption growth, licence recovery progress, champion cohort changes), you need to save a snapshot at the end of each reporting cycle. When you load multiple snapshots on the **Snapshot Manager** page, the **Trends** page unlocks all 6 chart categories.

### 7.2 What's in a snapshot?

Each snapshot is a JSON file containing:

- **Meta** — report date, reporting period, snapshot creation timestamp, user count, cohort filter, label
- **KPIs** — frozen headline metrics (Active/Churned/Lost/Never counts, licence utilisation %, reclaim target, recoverable cost, champion counts, prompt totals)
- **Apps** — per-app user counts, action totals, avg days-ago
- **Organisations** — top 25 by active users with active/prompts/viva breakdown
- **Themes** — Viva use-case categories with % contribution
- **Agents** — agent counts + response totals
- **Recovery** — reclaim target count + per-org breakdown
- **User sample** — top 100 champions + all reclaim candidates (kept small — full detail not stored)
- **Reclaim actions** — per-UPN state, notes, assignee, history — persists across save/load

**Typical size:** 50-200 KB per snapshot.

### 7.3 Monthly cadence

**Month 1 — establish baseline:**

1. Load all your Copilot exports as usual
2. Navigate to **Snapshot Manager** (nav sidebar, under "TRENDS & HISTORY")
3. In the "Save Current Snapshot" panel, enter a label (e.g. `july-monthly` or `baseline`)
4. Click **💾 Save Snapshot JSON** — the file downloads:
   ```
   Snapshot_2026-07_july-monthly.json
   ```
5. Save this file in a `snapshots/` folder next to your dashboard HTML file (or wherever you keep monthly reporting artifacts)

**Month 2 onwards:**

1. Export your fresh Copilot data from Admin Centre + Viva
2. Load the fresh data into the dashboard as usual
3. Navigate to **Snapshot Manager**
4. Click **📁 Select Snapshot Files** and select your prior month's JSON (Ctrl+click for multi-select if loading more than one)
5. Save this month's snapshot with a label
6. The Snapshot Manager will show all loaded snapshots with health warnings if there are duplicate months or gaps

### 7.4 Using loaded snapshots

Once 2+ snapshots are loaded:

**Trends page** shows:
- 6 headline KPI cards with current value + Δ vs prior month + inline sparkline
- Adoption Trend (multi-line)
- Consumption Trend (multi-line)
- Champion Growth (stacked bars)
- Retention Trend (stacked bars)
- Application Adoption Trend (multi-line)
- Organisation Growth Leaderboard (delta-sorted table with per-org sparklines)
- Auto-generated Trend Insights narrative

**Executive Brief export** automatically appends a "Historical Trend Context" section with the 6-KPI delta table.

**Trend Report export** (new export in the menu) generates a dedicated multi-month markdown report with per-metric tables and auto-generated recommendations based on delta analysis.

### 7.5 Snapshot management best practices

- **One snapshot per calendar month** — the Snapshot Manager auto-detects duplicates
- **Consistent labels** — pick a naming convention (e.g. `monthly`, `mid-month`, `year-end`) and stick to it
- **Keep 12+ months** for year-over-year comparison
- **Version-control the snapshots folder** — snapshots are JSON, they diff cleanly in git
- **Never edit snapshot JSON by hand** — the dashboard validates schema on load

### 7.6 Snapshot health warnings

The Snapshot Manager auto-detects:

| Warning | Meaning | Fix |
|---|---|---|
| Duplicate months | Two snapshots for the same month | The most recent snapshot wins; delete the older one via the 🗑 button |
| Month gap | Missing month(s) between loaded snapshots | Trend charts will interpolate but show a break; either add the missing snapshot or accept the gap |
| Mixed schema versions | Snapshots from different dashboard versions | Newer schema is used; older snapshots may be missing newer fields (safe to load) |

---

## 8. Licence Reclaim workflow

The **Licence Reclaim** page (new in v8) implements an enterprise-grade workflow for managing dormant premium licences.

### 8.1 Prerequisites

- **Readiness Report loaded** — the reclaim workflow uses the `Has Copilot license assigned` column to identify premium licensed users
- Without the Readiness Report, the Licence Reclaim page shows an empty state prompting you to load it

### 8.2 The 5-state pipeline

Each dormant licensed user progresses through this workflow:

```
🔴 Identified → 🟡 Contacted → 🔵 Grace Period → 🟢 Saved
                                              → 🟣 Reclaimed
```

| State | Meaning | Icon | Typical duration |
|---|---|---|---|
| Identified | Zero-prompt premium user auto-detected | 🔴 | 0-7 days before outreach |
| Contacted | Adoption team has reached out (email, comms) | 🟡 | 7-14 days awaiting response |
| Grace Period | User given 14 days to activate | 🔵 | 14 days |
| Saved | User activated within grace — licence retained | 🟢 | Terminal |
| Reclaimed | Licence reallocated to another user | 🟣 | Terminal |

### 8.3 Using the workflow

**Detection:** The dashboard auto-populates the candidate list from users where `Has Copilot license assigned = TRUE` and `Prompts submitted for All Apps = 0`.

**State transitions:**
- **Individual** — click the state dropdown on a row to change one user's state
- **Batch** — tick multiple candidates via checkboxes, select target state from the top dropdown, click **Apply**

**Aging warnings** — the "In State" column shows how long each user has been in their current state:
- Green: <7 days
- Amber: 7-14 days (approaching grace/response deadline)
- Red: 14+ days (overdue action needed)

**Per-user metadata:**
- **Assignee** — free-text field for the person owning this reclaim
- **Notes** — free-text for context, correspondence log, etc.
- Both fields persist inside the snapshot JSON

### 8.4 Financial impact

The page shows 4 KPI cards using your currency from the **Value Calculator** page:

- **Identified (unclaimed)** — annualised cost of licences still needing action
- **In-Flight (workflow)** — licences currently being processed (Contacted + Grace)
- **Reclaimed (recovered)** — actual savings from workflow
- **Total Potential** — full addressable spend

### 8.5 Auto-recommendations

The dashboard analyses your reclaim pipeline and generates action recommendations:

- "Send onboarding email to N Identified users"
- "Follow up with N Contacted users — 14+ days elapsed without response"
- "Transition N Grace users to Reclaimed — grace period expired"

### 8.6 Exports

Two exports available from the Licence Reclaim page (and also from the main Export dropdown):

**Reclaim Outreach List (CSV)** — per-user actionable list for the adoption team:

| Column | Purpose |
|---|---|
| UPN | Primary key |
| Display Name | Human-readable |
| Organisation | For team assignment |
| Reclaim State | Current state name |
| Days Inactive | Since last activity |
| Days In Current State | Aging indicator |
| Assignee | Who's owning this |
| Notes | Free-text context |
| Recommended Action | Auto-generated |
| Annual Cost at Risk | Currency-formatted |

Filename: `CopilotReclaimOutreach_YYYY-MM-DD.csv`

**Reclaim Action Plan (Markdown)** — executive summary suitable for MRR/SteerCo:

- Executive summary paragraph
- Reclaim pipeline table (state × count × annualised cost)
- Immediate next actions
- Top organisations affected
- State definitions reference

Filename: `CopilotReclaimPlan_YYYY-MM-DD.md`

### 8.7 State persistence across snapshots

**Reclaim state travels inside the snapshot JSON.** When you save a snapshot on the Snapshot Manager, the current `RECLAIM_ACTIONS` object (all state, assignees, notes, history) is baked into the JSON. When you load that snapshot later, the workflow picks up where it left off.

This means:
- The reclaim workflow survives across dashboard reloads
- You can share reclaim state with colleagues by sending the JSON
- You can time-travel to prior states by loading old snapshots
- The **Reclaim Progress trend chart** on the Licence Reclaim page shows Identified/Reclaimed/Saved counts over time (from stored reclaim actions in each snapshot)

---

## 9. Troubleshooting

### Viva shows 0% match rate

1. **No Admin Centre file loaded** — Viva join needs UPNs from the Active User Report or User Details Report to compute SHA-256 hashes. Load at least one Admin Centre file alongside Viva.
2. **Tenant anonymisation enabled** — if Admin Centre exports show GUIDs, the UPNs are wrong for hashing. Fix via Admin Centre → Settings → Org settings → Reports → uncheck concealed names.
3. **User Details Report missing** — this contains `User guid` for direct GUID-to-PersonId matching, which is more reliable than hash matching. Load it alongside Viva if the match rate is low.

Browser console (F12) logs: `Viva join: 1847/1923 (96%)`

### Licence count looks higher than expected on Overview

The Active User Report includes users without a confirmed paid licence (unlicensed Chat web users). Load the Readiness Report and check **Has Licence** on the Readiness KPI cards for the authoritative licensed user count. See [Section 5](#5-understanding-licence-counts-in-the-dashboard).

### Agent tiles show Agent ID instead of a name

The Copilot Agent Activity Report often has a blank `App Name` column for custom agents. Load the **Declarative Agents — Agent Summary** file (`DeclarativeAgents_Agents_...`) — this contains the real `Agent name` field. The dashboard joins these files on Agent ID automatically.

### Agents page shows no creator information

The creator/owner column comes from the **Declarative Agents — Creator Detail** file (`DeclarativeAgents_Users_...`). Load this file to populate the "Agents grouped by creator" table and the Top creators bar chart.

### VIP users show as "not found"

1. Is the **Email** column populated with the exact UPN from the Admin Centre exports?
2. Does the email domain match? Some tenants use subdomain variants for different user groups.
3. Is Admin Centre data loaded? VIP matching runs against the merged user population.
4. Check browser console (F12): `VIP match: 15/19 | email:14 exactName:1 fuzzy:0 upn:0 unmatched:4`

### Dates look wrong (off by several months)

The dashboard parses Viva `MetricDate` and Admin Centre date fields as **DD/MM/YYYY** by default (e.g. `05/10/2025` = 5th October 2025). Check `Report Refresh Date` against your known export date to confirm your tenant's format.

### File loads but table is empty

Usually means user anonymisation is enabled (GUIDs instead of names) or the file encoding is not UTF-8. Re-export after disabling the concealed names setting in Admin Centre → Settings → Org settings → Reports.

### Export menu not visible in Admin Centre

You need the **Reports Reader** role minimum. Ask your Global Admin to assign it via Entra ID → Roles and administrators → Reports Reader.

---

## File naming reference

File type is auto-detected from column headers — filename does not matter. Typical export names for reference:

```
CopilotActivityUserDetailV4_<date>.csv             ← Active User Report          (Section 2.1)
CopilotEDPActivityUserDetailV3_<date>.csv          ← User Details Report          (Section 2.2)
CopilotReadinessActivityUserDetail_<date>.csv      ← Readiness Report             (Section 2.3)
CopilotAgentActivityAgentDetailV2_<date>.csv       ← Copilot Agent Activity       (Section 2.4)
DeclarativeAgents_Agents_<days>_<datetime>.csv     ← Declarative Agents Summary   (Section 2.5)
DeclarativeAgents_Users_agents_<days>_<datetime>.csv  ← Declarative Agents Creators (Section 2.6)
Copilot_dashboard_metric_<date>.csv                ← Viva Insights Export         (Section 3)
VIP_Users_<cohort>.xlsx                            ← Your VIP list (any name)     (Section 4)
```

---

*For questions about the dashboard tool itself, see the [README](./README.md).*
