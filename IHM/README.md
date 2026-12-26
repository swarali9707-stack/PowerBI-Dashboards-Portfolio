# Data Team Dashboard — Weekly & Monthly Engineering KPIs (Power BI PBIP)

A clean **Data Team Performance & Delivery Dashboard** built with **Power BI Project (PBIP)**, **TMDL** (Tabular Model Definition Language), **DAX**, and **Power Query (M)** — featuring **Deneb (Vega)** custom visualizations.

> **Privacy & Synthetic Data Notice**
> This repository contains **100% synthetic/anonymized demo data** (`sample_data/`) and placeholder identifiers (`Developer 01`–`Developer 10`, `DV000001`–`DV000010`, `DT-0001`). All internal SharePoint URLs, employee names, SGIDs, and live workspace bindings have been removed.

---

## Dashboard Preview

| Weekly Report | Monthly Report |
| :---: | :---: |
| ![Weekly Report](./docs/screenshots/01-weekly-report.png) | ![Monthly Report](./docs/screenshots/02-monthly-report.png) |

---

## Key Capabilities (2 Report Pages)

- **Weekly Report** — Sprint/week delivery tracking (`In Progress` vs. `Completed`), Bug vs. Change mix, complexity breakdown (`Simple`, `Medium`, `Complex`), code review participation, task reopenings, regressions, and time spent per developer.
- **Monthly Report** — Aggregated monthly throughput, functional vs. technical topic coverage, productivity time, and team quality indicators.

---

## Architecture

```mermaid
flowchart LR
    subgraph Prod["Production Data Source"]
        S["SharePoint (Excel)\n(Master KPI Workbook:\nStories, Manual Quality Metrics\n& Developer Roster)"]
    end

    S --> B["Power Query M\n(Transformations, Standardization\n& Parameterized Paths)"]
    B --> C["Semantic Model (TMDL)\n3 Source Tables + 5 Calculated Tables\nDAX Measures & Date Table"]
    C --> D["Power BI Report (PBIR)\n2 Pages (Weekly & Monthly)\nDeneb / Vega Custom Visuals"]
```

> **Note for Portfolio Repo:** In this public copy, the production **SharePoint (Excel)** connection is replaced by **synthetic CSV datasets** (`IHM/sample_data/`) via the `SampleDataPath` Power Query parameter so anyone can safely inspect and refresh the report without corporate access or sensitive data.

---

## Repository Structure

```text
IHM/
├── Data Team Dashboard.pbip              # Power BI Project entry point
├── Data Team Dashboard.Report/           # PBIR report definition (2 pages, StaticResources)
├── Data Team Dashboard.SemanticModel/    # TMDL semantic model (tables, DAX, expressions)
├── sample_data/                          # 3 synthetic CSV files for local refresh & testing
└── README.md
```

---

## How to Open & Refresh Locally

1. Clone this repository.
2. Open `IHM/Data Team Dashboard.pbip` in **Power BI Desktop** (latest version with PBIP/TMDL support enabled).
3. If your clone path differs from `C:\PBI-GitHub\PowerBI-Portfolio\IHM\sample_data\`:
   - Go to **Home → Transform data → Edit parameters**.
   - Update `SampleDataPath` to your local `.../IHM/sample_data/` folder path (include the trailing backslash `\`).
4. Click **Refresh** to load the 3 synthetic CSV datasets and populate all visuals.
