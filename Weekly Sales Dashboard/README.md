# Weekly Sales Dashboard — Budget vs. Actual & Multi-Currency Analytics (Power BI PBIP)

An executive **Regional Weekly Sales & Budget Variance Dashboard** built with **Power BI Project (PBIP)**, **TMDL** (Tabular Model Definition Language), **DAX**, and **Power Query (M)** — covering multi-currency conversion (`CUR-B` → `CUR-A`), division breakdowns (`Division A`, `Division B`, `Division C`), external vs. intercompany sales, and general ledger adjustments.

> **Privacy & Synthetic Data Notice**
> This repository contains **100% synthetic/anonymized demo data** (`sample_data/`) and placeholder identifiers (`SKU-0001`, `Customer 01`, `Demo Product 01`, `DEMO SALES` logo). All internal SharePoint URLs, corporate logos, live workspace bindings, and the 130 MB cached dataset have been removed.

---

## Dashboard Preview

| Sales Analysis (`2023–2024`) | Detailed View of Sales vs. Budget |
| :---: | :---: |
| ![Sales Analysis](./docs/screenshots/01-sales-analysis.png) | ![Sales vs Budget](./docs/screenshots/02-sales-vs-budget.png) |

---

## Key Capabilities (4 Report Pages)

- **External Sales** — External vs. Intercompany sales performance by division and region.
- **Budget/Sales Analysis** — Actual vs. Budget variance tracking across divisions (`Division A`, `Division B`, `Division C`) and regions (`Region A` / `Region B`).
- **Weekly, Monthly & Yearly Analysis** — Multi-granularity trend views with dynamic `CUR-B` → `CUR-A` exchange rate conversion.
- **Summary View (`Page 1`)** — High-level sales overview.

---

## Architecture

```mermaid
flowchart LR
    subgraph Prod["Production Data Source"]
        S["Power BI Dataflows\n(Weekly Sales Region A & Region B, Budgets,\nGeneral Ledger, Item Master\n& Exchange Rates)"]
    end

    S --> B["Power Query M\n(Dataflow Ingestion, Type Casting\n& Parameterized Paths)"]
    B --> C["Semantic Model (TMDL)\nStar Schema + FX Conversion\nGL Adjustments & Variance DAX"]
    C --> D["Power BI Report (PBIR)\n4 Pages · Multi-Currency Views"]
```

> **Note for Portfolio Repo:** In this public copy, the production **Power BI Dataflows** connections are replaced by **synthetic CSV datasets** (`Weekly Sales Dashboard/sample_data/`) via the `SampleDataPath` Power Query parameter so anyone can safely inspect and refresh the report without corporate access or sensitive data.

---

## Repository Structure

```text
Weekly Sales Dashboard/
├── Weekly Sales Dashboard.pbip              # Power BI Project entry point
├── Weekly Sales Dashboard.Report/           # PBIR report definition (4 pages, StaticResources)
├── Weekly Sales Dashboard.SemanticModel/    # TMDL semantic model (tables, relationships, DAX)
├── sample_data/                             # 8 synthetic CSV files for local refresh & testing
└── README.md
```

---

## How to Open & Refresh Locally

1. Clone this repository.
2. Open `Weekly Sales Dashboard/Weekly Sales Dashboard.pbip` in **Power BI Desktop** (latest version with PBIP/TMDL support enabled).
3. If your clone path differs from `C:\PBI-GitHub\PowerBI-Portfolio\Weekly Sales Dashboard\sample_data\`:
   - Go to **Home → Transform data → Edit parameters**.
   - Update `SampleDataPath` to your local `.../Weekly Sales Dashboard/sample_data/` folder path (include the trailing backslash `\`).
4. Click **Refresh** to load the 8 synthetic CSV datasets and populate all visuals.
