# Power BI Dashboards Portfolio

A curated showcase of production-grade **Power BI** dashboards structured in **PBIP** (Power BI Project) format with **TMDL** semantic models, **DAX**, and **Power Query (M)**.

> All published projects use **100% synthetic/anonymized demo data** with corporate branding, internal URLs, and personal identifiers removed.

---

## Featured Dashboards

### 1. [Support N1 — Operational KPI & SLA Analytics Dashboard](./SupportN1/README.md)

An end-to-end IT Support Level 1 (N1) operations and SLA monitoring dashboard built from **Jira REST API** and **SharePoint (Excel)** data sources *(substituted with synthetic CSV datasets in this public portfolio copy)*.

- **Scale:** 21 report pages · 32 bookmarks · 50+ tables · custom visuals (`Deneb`, `Sparklines`, `advanceCard`, `RadarChart`, etc.)
- **Tech Stack:** `Power BI` · `PBIP` · `TMDL` · `DAX` · `Power Query (M)` · `Jira REST API` · `SharePoint`
- **Highlights:** Priority-based TTR bucketing (`P1`–`P4`), role-playing date relationships, M vs. M-1 SLA variance tracking, call center telemetry, backlog aging, and ticket quality scoring.

[![Support N1 Dashboard Preview](./SupportN1/docs/screenshots/01-kpi-homepage.png)](./SupportN1/README.md)

**[Explore Support N1 documentation & all 12 screenshots →](./SupportN1/README.md)**

---

### 2. [Support N2 — Operational, IDOC & FI-CO Analytics Dashboard](./SupportN2/README.md)

An end-to-end IT Support Level 2 (N2), **SAP IDOC/EDI**, and **FI-CO Process Monitoring** dashboard built from **Jira REST API** and **SharePoint (Excel / CSV)** data sources *(substituted with synthetic CSV datasets in this public portfolio copy)*.

- **Scale:** 61 report pages · 34 source tables + calculated tables · interactive slicers & historic drill views
- **Tech Stack:** `Power BI` · `PBIP` · `TMDL` · `DAX` · `Power Query (M)` · `Jira REST API` · `SharePoint`
- **Highlights:** Agency & Warehouse ticket backlogs, daily/weekly/monthly production tracking, IDOC error monitoring (`ASN`, `OrdAck`, `OrdChg`, `Stock Gap`), and FI-CO sanity checks (`Fin Check A`, `Payment Check`, `Account Setup`, `Batch Processing`, `POS Posting`, `Reject Check`).

[![Support N2 Dashboard Preview](./SupportN2/docs/screenshots/01-kpi-homepage.png)](./SupportN2/README.md)

**[Explore Support N2 documentation & all 4 screenshots →](./SupportN2/README.md)**

---

### 3. [Data Team Dashboard — Weekly & Monthly Engineering KPIs](./IHM/README.md)

A sleek **Data Team Performance & Delivery Dashboard** built from **SharePoint (Excel)** data sources *(substituted with synthetic CSV datasets in this public portfolio copy)* featuring **Deneb (Vega)** custom visuals.

- **Scale:** 2 report pages (`Weekly Report`, `Monthly Report`) · 3 source tables + 5 calculated tables
- **Tech Stack:** `Power BI` · `PBIP` · `TMDL` · `DAX` · `Power Query (M)` · `Deneb / Vega` · `SharePoint`
- **Highlights:** Bug vs. Change mix, Functional vs. Technical coverage, developer complexity matrices (`Simple` / `Medium` / `Complex`), quality reopen/regression tracking, and code review participation.

[![Data Team Dashboard Preview](./IHM/docs/screenshots/01-weekly-report.png)](./IHM/README.md)

**[Explore Data Team Dashboard documentation & screenshots →](./IHM/README.md)**

---

### 4. [Weekly Sales Dashboard — Budget vs. Actual & Multi-Currency Analytics](./Weekly%20Sales%20Dashboard/README.md)

An executive **Regional Weekly Sales & Budget Variance Dashboard** (`2023–2024`) built from **SharePoint (Excel)** data sources *(substituted with synthetic CSV datasets in this public portfolio copy)*.

- **Scale:** 4 report pages · 8 source tables + calculated tables · dynamic FX conversion (`CUR-B` → `CUR-A`)
- **Tech Stack:** `Power BI` · `PBIP` · `TMDL` · `DAX` · `Power Query (M)` · `SharePoint`
- **Highlights:** Actual vs. Budget gauges across `Region A` & `Region B`, comparative regional bars, division breakdowns (`Division A`–`Division D`), and external vs. intercompany analysis.

[![Weekly Sales Dashboard Preview](./Weekly%20Sales%20Dashboard/docs/screenshots/01-sales-analysis.png)](./Weekly%20Sales%20Dashboard/README.md)

**[Explore Weekly Sales Dashboard documentation & screenshots →](./Weekly%20Sales%20Dashboard/README.md)**
