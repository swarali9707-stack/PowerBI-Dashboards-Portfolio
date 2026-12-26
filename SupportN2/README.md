# Support N2 — Operational, IDOC & FICO Analytics Dashboard (Power BI PBIP)

An end-to-end **IT Support Level 2 (N2), SAP IDOC, & FI-CO Process Monitoring Dashboard** built with **Power BI Project (PBIP)**, **TMDL** (Tabular Model Definition Language), **DAX**, and **Power Query (M)**.

> **Privacy & Synthetic Data Notice**
> This repository contains **100% synthetic/anonymized demo data** (`sample_data/`) and placeholder identifiers (`Agent 01`, `Consultant 01`, `AGD-000001`, `ENT-000001`). All internal endpoints, employee names, SGIDs, corporate branding, and live workspace bindings have been removed.

---

## Dashboard Preview

| Executive Home (`Support N2 KPI Dashboard`) | Production Bookmarks | Warehouse Bookmarks |
| :---: | :---: | :---: |
| ![KPI Home](./docs/screenshots/01-kpi-homepage.png) | ![Production Bookmarks](./docs/screenshots/02-production-bookmarks.png) | ![Warehouse Bookmarks](./docs/screenshots/03-warehouse-bookmarks.png) |

| Process Monitoring Bookmarks | IDOC Tracking | Ticket Status Tracking |
| :---: | :---: | :---: |
| ![Process Monitoring](./docs/screenshots/04-process-monitoring-bookmarks.png) | ![IDOC Tracking](./docs/screenshots/05-idoc-tracking.png) | ![Ticket Status](./docs/screenshots/06-ticket-status-tracking.png) |

| TTR Analysis |
| :---: |
| ![TTR](./docs/screenshots/07-ttr.png) |

---

## Key Capabilities (61 Report Pages)

- **Executive Home (`Homepage`)** — Unified view of N2 Agency & Warehouse ticket volumes, backlog health, and automation/process KPIs.
- **Ticket & Backlog Analytics** — Open backlog, aging balance, escalations, reopens, and assignee/domain breakdowns (`Backlog AGD`, `Backlog Ent`, `Balance agée_Agence`, `By Assignee`, `TTR`).
- **Production Tracking** — Daily, weekly, and monthly created vs. resolved trends (`Production`, `Total Production`, `AG/ENT Production`).
- **SAP IDOC & EDI Monitoring** — Error counts, opening vs. resolved trends, and message-level diagnostics (`IDOCS`, `DESADV`, `ORDRSP`, `WPUFIB`, `Idoc Entrepot`, `Image de Stock`).
- **FI-CO & Sanity Checks** — Accounting reconciliation errors, rejected postings, and process monitoring (`Finances`, `2366`, `2318`, `DZ`, `ZH`, `ZT`, `PNS`).

---

## Architecture

```mermaid
flowchart LR
    subgraph Prod["Production Data Sources"]
        J["Jira REST API\n(N2 Incidents, History, Backlog,\nEscalations, TTR & Production)"]
        S["SharePoint (Excel / CSV)\n(IDOC/EDI Logs, FI-CO Sanity Checks,\nPNS Comparisons & Backlog Snapshots)"]
    end

    J --> B["Power Query M\n(API Pagination, Transformations\n& Parameterized Paths)"]
    S --> B
    B --> C["Semantic Model (TMDL)\n34 Source Tables + Calculated Tables\nDAX Measures & Date Hierarchies"]
    C --> D["Power BI Report (PBIR)\n61 Pages · Interactive Slicers & Views"]
```

> **Note for Portfolio Repo:** In this public copy, the production **Jira REST API** and **SharePoint** connections are replaced by **synthetic CSV datasets** (`SupportN2/sample_data/`) via the `SampleDataPath` Power Query parameter so anyone can safely inspect and refresh the report without corporate access or sensitive data.

---

## Repository Structure

```text
SupportN2/
├── Support N2-KPI-Dashboard.pbip              # Power BI Project entry point
├── Support N2-KPI-Dashboard.Report/           # PBIR report definition (61 pages, StaticResources)
├── Support N2-KPI-Dashboard.SemanticModel/    # TMDL semantic model (tables, relationships, expressions, DAX)
├── sample_data/                               # 34 synthetic CSV files for local refresh & testing
└── README.md
```

---

## How to Open & Refresh Locally

1. Clone this repository.
2. Open `SupportN2/Support N2-KPI-Dashboard.pbip` in **Power BI Desktop** (latest version with PBIP/TMDL support enabled).
3. If your clone path differs from `C:\PBI-GitHub\PowerBI-Portfolio\SupportN2\sample_data\`:
   - Go to **Home → Transform data → Edit parameters**.
   - Update `SampleDataPath` to your local `.../SupportN2/sample_data/` folder path (include the trailing backslash `\`).
4. Click **Refresh** to load the 34 synthetic CSV datasets and populate all visuals.
