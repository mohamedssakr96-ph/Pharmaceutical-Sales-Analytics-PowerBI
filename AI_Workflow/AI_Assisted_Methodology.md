# AI-Assisted Analytics Methodology (Human-in-the-Loop)

This project demonstrates how **Generative AI** can be used as an analytical accelerator—not an autopilot—across the full Business Intelligence lifecycle. Every metric, relationship, and insight was directed, implemented, and verified by the project owner.

---

## Workflow Division: Human Ownership vs. AI Assistance

| Phase | How AI Assisted | What the Analyst Owned & Verified |
| --- | --- | --- |
| **1. Data Profiling & EDA** | Generated Python profiling scripts to check 254,082 rows, functional dependencies, IQR fences, and exact reconciliation totals. | Defined business questions, interpreted the 2018 Poland anomaly, and decided to retain negative sales as Returns rather than filtering them out. |
| **2. Power Query & Star Schema** | Drafted initial M cleaning steps (whitespace trimming, double-space collapsing, `3 × IQR` outlier flags) and Star Schema layout. | Built the 6-table Star Schema + `Dim_Warehouse_CoG` in Power BI Desktop, verified `1:*` single-direction relationships, and resolved `Token Eof` M syntax errors. |
| **3. DAX Measures** | Proposed filter-context-safe DAX patterns (`RANKX`, `Seasonal Index`, `Weighted ASP`, `Drillthrough Title`). | Implemented all measures in `_Mesures`, debugged context issues in Power BI Desktop, and verified visual outputs against Python baselines. |
| **4. Dashboard Design & UX** | Generated custom JSON theme (`pharma_executive_theme.json`) and layout wireframes (`1920×1080`). | Built all 62+ visuals across 5 core pages + 1 hidden `Entity Detail` drill-through page, added `Home` & `Clear all slicers` buttons, and refined readability. |
| **5. Portfolio Audit & Documentation** | Audited the `.pbix` report definition structure and drafted structured Markdown documentation. | Reviewed findings, removed misleading slicers from static insight cards, and controlled final scope. |

---

## Real Issues Caught & Corrected During Development

Using AI without verification introduces silent bugs. Below are actual issues caught and resolved during this build:

1. **`RANKX` Returning `1` for All Sales Reps:** Initial table used `Fact_Pharma_Sales` columns instead of `Dim_SalesTeam[Name of Sales Rep]`, breaking `ISINSCOPE` and `ALLSELECTED(Dim_SalesTeam)`. Fixed by switching visual columns to the dimension table.
2. **`Seasonal Index` Stuck at `1.00`:** Visual displayed `Month Name` while the measure used `ALLSELECTED(Dim_Calender[month])`. Fixed by referencing `ALL(Dim_Calender[Month Name], Dim_Calender[month])`.
3. **Static Insights + Misleading Slicers:** Page 5 (`Executive Insights & Actions`) originally included `Year`, `Country`, and `Channel` slicers above static text boxes—creating the false impression that narrative text updated dynamically. Removed slicers from Page 5 to preserve analytical honesty.
4. **Power Query M Concatenation Error:** Pasting two `let ... in` blocks triggered `Token Eof expected`; resolved by merging into a single Power Query pipeline and matching exact column casing.

---

## Transparency & Validation Boundaries

* **Verified Directly from Raw CSV (`pharma-data.csv`):** All headline totals (`$11.80B` Net Sales, `$11.95B` Gross Sales, `1.23%` Return Rate, `28.68M` Net Quantity), YoY rates, Poland 2018-only presence, 83% top-5 distributor concentration, Seasonal Index values, and quantity-weighted Center of Gravity coordinates.
* **Verified from `.pbix` Report Definition:** All 6 pages, canvas dimensions (`1920×1080`), visual types, field bindings, button actions (`PageNavigation`, `ClearAllSlicers`), and `Entity Detail` hidden drill-through setup.
* **Pending Independent Model Export:** Because the `.pbix` `DataModel` is stored as a compressed binary (`ABF`), full automated extraction of internal DAX/M scripts requires exporting to **`.pbip`** or **DAX Studio**.