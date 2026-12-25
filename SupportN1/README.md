# Support N1 — Operational KPI & SLA Analytics Dashboard (Power BI PBIP)

An end-to-end **IT Support Level 1 (N1) Operational & SLA Performance Dashboard** built with **Power BI Project (PBIP)**, **TMDL** (Tabular Model Definition Language), **DAX**, and **Power Query (M)**.

> **Privacy & Synthetic Data Notice**
> This repository contains **100% synthetic/anonymized demo data** (`sample_data/`) and placeholder identifiers (`Vendor`, `DEMO-000001`, `AG000001`, `Agent 01`). All internal endpoints, corporate logos, employee identifiers, and live workspace bindings have been removed.

---

## Dashboard Preview

| KPI Executive Home | Backlog Trend | Gross & Net TTR |
| :---: | :---: | :---: |
| ![KPI Home](./docs/screenshots/01-kpi-homepage.png) | ![Backlog](./docs/screenshots/05-backlog.png) | ![Gross & Net TTR](./docs/screenshots/06-gross-net-ttr.png) |

| SLA KPIs — Current Month (M) | SLA KPIs — Previous Month (M-1) | SLA Raw Data View |
| :---: | :---: | :---: |
| ![KPI SLA CM](./docs/screenshots/02-kpi-sla-cm.png) | ![KPI SLA PM](./docs/screenshots/03-kpi-sla-pm.png) | ![KPI SLA Raw Data](./docs/screenshots/04-kpi-sla-raw-data.png) |

| Resolution Time by Category | Production Tracking | Answer Rate |
| :---: | :---: | :---: |
| ![Resolution by Category](./docs/screenshots/07-resolution-by-category.png) | ![Production](./docs/screenshots/08-production.png) | ![Answer Rate](./docs/screenshots/09-answer-rate.png) |

| Calls by Half-Hour (TDH) | Call Duration | Avg & Max Wait Time |
| :---: | :---: | :---: |
| ![Calls by Half-Hour](./docs/screenshots/10-calls-by-half-hour.png) | ![Call Duration](./docs/screenshots/11-call-duration.png) | ![Wait Time Avg & Max](./docs/screenshots/12-wait-time-avg-max.png) |

---

## Key Capabilities & Report Pages (21 Pages, 32 Bookmarks)

- **Executive KPI Home (`KPI-HomePage`)** — Consolidated view of N1 SLA KPIs (KPI-1 through KPI-9), targets, and variance indicators.
- **SLA Performance (`KPI-SLA_M & M-1`, `KPI SLA - Données brutes`)** — Current month vs. previous month comparisons with bookmark-driven matrix views.
- **Backlog & Aging (`Backlog`, `Balance agée jSDAT`)** — Open ticket distribution by aging bucket, assignment group, and agent.
- **Resolution Time (`Gross & Net TTR`, `Temps de Résolution /Thème`, `/Catégorie & Sous-Categorie`)** — Priority-based resolution time bands (`P1`–`P4`) and cumulative distributions.
- **Telephony Analytics (`Taux de décroché`, `NB d'appels par TDH`, `Durée d'appels`, `Durée moyenne et max d'attente`)** — Answer rate, half-hour arrival curves, average/max wait times, and handling duration tracking.
- **Quality & Reopens (`Evaluation`, `Tickets Réouvert`, `Tickets escaladés à tort`)** — Ticket quality scores (Completeness, Handling, Response Time), reopen rates, and mis-escalation tracking.
- **Self-Service Extracts (`Excel Extraction`, `Excel Extraction-Current Month`)** — Dedicated hidden export pages for operational drill-through.

---

## Architecture

```mermaid
flowchart LR
    subgraph Prod["Production Data Sources"]
        J["Jira REST API\n(Tickets, History, TTR/TTA,\nEscalations & Reopens)"]
        S["SharePoint (Excel)\n(Call Center Logs, Staff Roster\n& Monthly Quality Scores)"]
    end

    J --> B["Power Query M\n(API Pagination, Transformations\n& Parameterized Paths)"]
    S --> B
    B --> C["Semantic Model (TMDL)\nStar Schema + 119 Date Tables\nDAX Measures & KPI Logic"]
    C --> D["Power BI Report (PBIR)\n21 Pages · 32 Bookmarks\nCustom Visuals (Deneb, Sparklines, etc.)"]
```

> **Note for Portfolio Repo:** In this public copy, the production **Jira REST API** and **SharePoint** connections are replaced by **synthetic CSV datasets** (`SupportN1/sample_data/`) via the `SampleDataPath` Power Query parameter so anyone can safely inspect and refresh the report without corporate access or sensitive data.

### Repository Structure

```text
SupportN1/
├── SupportN1-KPI-Dashboard.pbip              # Power BI Project entry point
├── SupportN1-KPI-Dashboard.Report/           # PBIR report definition (21 pages, 32 bookmarks, StaticResources)
├── SupportN1-KPI-Dashboard.SemanticModel/    # TMDL semantic model (tables, relationships, expressions, DAX)
├── sample_data/                              # 28 synthetic CSV files (854 KB) for local refresh & testing
└── README.md
```

---

## Technical Highlights

- **PBIP + Git-Ready Structure:** Source-controlled report JSONs and TMDL definitions with `.pbi/` caches and `localSettings.json` excluded via `.gitignore`.
- **Parameterized Data Ingestion:** Centralized `SampleDataPath` Power Query parameter in `expressions.tmdl` — swap one path to point to a new folder or adapt to REST API / SharePoint / SQL sources.
- **DAX Modeling:**
  - Role-playing calendar relationships via `USERELATIONSHIP` (created date, resolution date, history date).
  - Priority-aware TTR bucketing (`P1`–`P4` calculated bands).
  - Rolling period comparisons (`M` vs `M-1`), cumulative distributions, and SLA threshold variance calculations.
- **Interactive UX:** 32 bookmarks powering period toggles (`M` / `M-1`, `Week` / `Month`), drill views, and extract switchers.

---

## How to Open & Refresh Locally

1. Clone this repository.
2. Open `SupportN1/SupportN1-KPI-Dashboard.pbip` in **Power BI Desktop** (latest version with PBIP/TMDL support enabled).
3. If your clone path differs from `C:\PBI-GitHub\PowerBI-Portfolio\SupportN1\sample_data\`:
   - Go to **Home → Transform data → Edit parameters**.
   - Update `SampleDataPath` to your local `.../SupportN1/sample_data/` folder path (include the trailing backslash `\`).
4. Click **Refresh** to load the 28 synthetic CSV datasets and populate all visuals.

### Adapting This Template to a New Organization
Because the full layout, relationships, bookmarks, and DAX patterns are preserved in PBIP/TMDL format, you can reuse this dashboard with your own ticketing/telephony sources by replacing the Power Query M partition steps in `SemanticModel/definition/tables/*.tmdl` (or `expressions.tmdl`) and mapping your column names to the existing schema.

---

## Requirements

- **Power BI Desktop** (PBIP / Enhanced Report Format `PBIR` & `TMDL` preview/GA)
- Custom visuals from AppSource (loaded automatically when online): `advanceCard`, `APMatrixCloud`, `CalendarVisual`, `Deneb`, `lineStackedColumnMatrix`, `payPalKPIDonutChart`, `RadarChart`, `simpleImage`, `sparklines`.
