<div align="center">

# PackLog
### Packing Inventory & Logistics Control Tower

**Monitor packaging consumption, shipment trends and replenishment risk in one operational workspace.**  
*Pantau bahan packing, tren ekspedisi dan risiko kehabisan persediaan.*

[Synthetic case study](CASE_STUDY.md) · [Control Tower v2](#control-tower-v2) · [Developer portfolio](https://github.com/wauprianto)

**Documentation-only portfolio · Private implementation**  
Portfolio snapshot: 29 December 2026

</div>

---

## Overview

PackLog is a logistics operations dashboard designed for recording packing supplies and daily expedition/package recaps. It brings stock movements, actual daily usage, historical trends, replenishment recommendations and forecast diagnostics together.

PackLog treats recorded shipping volumes and recorded material usage as separate measures. Packaging stock is organized by unit of measure: rolls, sheets and pieces cannot simply be summed into a meaningful combined quantity.

## Product workflow

```mermaid
flowchart LR
  A[Stock in / stock out] --> B[Inventory by item and unit]
  C[Daily shipment records] --> D[Expedition analytics]
  B --> E[Control Tower]
  D --> E
  E --> F[Forecast evaluation]
  E --> G[Restock review]
  F --> G
  G --> H[Operational decision and reporting]
```

*Illustrative product workflow; private data sources and deployment configuration are omitted.*

## Core capabilities

| Area | Product functionality |
| --- | --- |
| Packing inventory | Item catalogue, recorded stock inflows/outflows, quantities separated by unit, and daily packing usage. |
| Expedition recap | Daily package totals by expedition, date filters, shipment trends and historical recaps. |
| Data ingestion | CSV, multi-month import and OCR-assisted input workflows with review; source material and incomplete imports need reconciliation. |
| Packing efficiency | Usage per 100 recorded packages, compared against the preceding equal-length window with explicit unit separation. |
| Restock planning | Prioritized recommendations based on actual quantities versus forecast-based alarms and operational assumptions. |
| Forecast intelligence | Rolling-origin one-day evaluation using MAE, RMSE and WAPE, plus a naïve baseline. Scenarios are advisory and do not replace the current model. |
| Reports | Operational charts and tables, Excel/PDF export and recap matrices. |
| Product interface | Industrial Liquid Glass, compact four-panel Home, accessible light/dark themes, responsive desktop sidebar/mobile navigation, courier-specific visual identity and optional details. |

## Control Tower v2

| Upgrade | Why it matters |
| --- | --- |
| **Compact operational overview** | Highlights daily brief, actual packing usage, stock risks and shipment metrics without hiding underlying details. |
| **Smart Restock Center** | Distinguishes observed stock from a forecast-based reorder alert. |
| **Packing Efficiency** | Normalizes recorded material usage by shipment volume; compares like-for-like periods and units. |
| **Forecast Intelligence** | Makes one-step prediction errors and the naïve benchmark visible over up to 90 days of rolling evaluation. |
| **Inventory consistency** | Input validation rejects invalid or excessive outgoing quantities. The documented atomic stock transaction option groups a stock movement and its quantity update, with duplicate-submission guards. |
| **Industrial Liquid Glass** | Updated Home, responsive navigation, theme support and expedition visuals; December 29 visual refinements preserve recorded analytics. |

A Vercel production build from the December 29 main-source update was reported READY at portfolio review. The application includes private operational data, so no production URL or invitation to use it is published here. A completed deployment is not a broad security or operational readiness certification.

## Worked case study

A fictional warehouse compares two equal reporting periods:

| Recorded metric | Previous | Current |
| --- | ---: | ---: |
| Packages shipped | 260 | 300 |
| Mailers used (pieces) | 300 | 330 |
| Mailer usage per 100 packages | 115.38 | 110.00 |
| Tape used (rolls) | 6 | 7 |
| Tape usage per 100 packages | 2.31 | 2.33 |

Mailer intensity fell by about **4.67%**, even though absolute usage rose. Tape intensity changed in the opposite direction. Check packaging mix, incomplete records and comparable work before claiming an efficiency improvement.

[Read the worked calculations, rolling forecast example and restock threshold](CASE_STUDY.md).

## Technology & engineering

**React · TypeScript · Vite · Express · Tailwind CSS · Supabase / PostgreSQL · Recharts · ExcelJS · jsPDF · optional Gemini · Vercel**

- Time-series evaluation, unit-aware aggregation, operational visualization and reporting.
- Transaction validation, duplicate-submission protection and documented synthetic stock-transaction tests.
- Local test files cover forecasting, calculations, imports, export and dashboard behavior; previous source release checks were reviewed, not rerun as part of this documentation-only refresh.

## Access & responsible use

PackLog is a private operational development project. This showcase publishes no source code, real shipment records, courier accounts, internal links, inventory counts, credentials or data-access details. Live workflow access, record permissions and recovery must be assessed separately; don't use a deployment status as evidence of access-control readiness.

Forecasts are estimates, not delivery promises. Usage intensity depends on recorded data quality and product mix. No public synthetic live demo was verified for this showcase.

---

## Bahasa Indonesia

PackLog membantu pencatatan stok bahan packing, rekap ekspedisi, analisis penggunaan bahan per 100 paket, Smart Restock Center dan Forecast Intelligence. Desain Industrial Liquid Glass dan Control Tower v2 memperjelas prioritas operasional dengan tetap menyediakan rincian.

[Studi kasus sintetis](CASE_STUDY.md) menunjukkan perhitungan efisiensi dan evaluasi forecasting; data operasional asli serta source code tetap privat.

---

**Portfolio by Prian** · [GitHub profile](https://github.com/wauprianto)  
© 2026 PackLog. All rights reserved. No license to the private application is granted.
