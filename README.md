# FinSight Distribution & Consumer Products Ltd. — Financial Analytics & Margin Compression Audit (FY 2024 – FY 2025)
## Project Overview
FinSight Distribution & Consumer Products Ltd. is a mid-sized Nigerian FMCG distributor operating across 8 commercial branches (Lagos, Abuja, Port Harcourt, Ibadan, Kano, Benin City, and Enugu). Despite aggressive topline revenue growth between FY 2024 and FY 2025, executive leadership observed severe profit margin compression and declining net operating cash flows. 

This Power BI financial reporting solution replaces manual branch Excel workbooks with an automated **Star Schema** data model, dynamic **DAX Time Intelligence**, an interactive **Profit & Loss (P&L) Statement**, and an **Executive Cost Driver Dashboard**.

---

## Dashboard Preview
* **Page 1 — Standardized Profit & Loss Statement:** 
* **Page 2 — Executive Margin & Cost Driver Dashboard:** `

---

## Executive Management Narrative

**To:** Managing Director & Executive Leadership Team  
**From:** Senior Business Intelligence Analyst  
**Subject:** Financial Performance Analysis (FY 2024 – FY 2025)  

### 1. The Core Problem: Why Revenue Growth Did Not Translate to Profit
Between FY 2024 and FY 2025, FinSight Distribution & Consumer Products Ltd. achieved strong commercial momentum, growing topline revenue by **52.6%** (from **₦1.41 billion** to **₦2.15 billion**), led by Wholesale Product Sales and Institutional Contracts across our Lagos, Abuja, and Port Harcourt hubs.

However, Net Profit Before Tax declined sharply (**-99.0%** YoY variance), causing our Net Profit Margin to compress from **-49.01%** in 2024 to **-63.91%** in 2025. Our general ledger audit reveals that operating and macroeconomic cost inflation significantly outpaced revenue growth, absorbing all incremental gross profit.

---

### 2. Key Operational & Macroeconomic Cost Drivers
Granular analysis across our **8 operating branches** and **12 cost centres** identified four primary drivers behind the margin squeeze:

1. **Energy & Power Escalation (Diesel & Generators):**  
   Generator diesel expenses surged by **183.23%** in 2025 (reaching **₦500.97 million**), driven by rising AGO prices and unreliable grid supply. High-volume hubs—particularly **Lagos Mainland (Ikeja)**, **Port Harcourt**, and **Kano**—experienced the steepest energy overhead spikes.
2. **Importation, Customs & FX Exposure:**  
   Importation and customs clearance costs rose by **135.17%**, compounded by **₦7.49 million** in realized Foreign Exchange Losses. Naira volatility directly inflated landed inventory costs faster than commercial teams adjusted wholesale and corporate contract pricing.
3. **Primary & Secondary Haulage Inflation:**  
   Combined Inbound Freight and Secondary Outbound Delivery expenses increased by **184.62%**, eroding gross margins on long-haul routes to Northern and South-Eastern branches (**Kano**, **Abuja**, and **Enugu**).
4. **Data Governance & Unallocated Overhead:**  
   Approximately **3%** of transactions lacked departmental attribution and **2%** lacked cost-centre tagging, reducing managerial accountability for discretionary spending in legacy Excel reports.

---

### 3. Strategic Recommendations for Executive Leadership
To restore profit margins while sustaining topline growth in 2026, management should execute three immediate initiatives:

1. **Deploy Hybrid Solar-Inverter Systems at Top Energy-Consuming Hubs:**  
   Prioritize capital allocation for solar-hybrid power retrofits at our top three diesel-consuming branches (**Port Harcourt**, **Lagos Mainland**, and **Kano**). Cutting generator runtime by 50–60% will directly reduce Occupancy Costs and yield a payback period within 14–18 months.
2. **Introduce FX-Indexed Pricing Clauses & Local Supplier Sourcing:**  
   Restructure Institutional and Wholesale contracts to include dynamic pricing tiers tied to exchange-rate bands, preventing realized FX losses from eroding margins. Simultaneously, qualify local packaging and consumable suppliers to reduce import duty exposure.
3. **Optimize Route Consolidation & Enforce ERP Cost-Centre Controls:**  
   Consolidate secondary outbound deliveries into scheduled full-truckload (FTL) runs for regional routes to curb per-unit haulage costs. Additionally, enforce mandatory `DepartmentID` and `CostCentreID` validation rules in the ERP so branch accountants cannot post unallocated expenses.

---

## Data Architecture & Technical Implementation
* **Data Cleansing (Power Query):** Standardized inconsistent text casing in transaction descriptions, enforced accounting data types, and mapped missing `DepartmentID` (3%) and `CostCentreID` (2%) records to an `"UNASSIGNED"` dimension key to preserve referential integrity.
* **Star Schema Data Model:** Modeled 1 central fact table (`FactFinancialTransactions` — 4,500 rows) connected via 1-to-Many single-direction relationships to 5 dimension tables (`DimAccount`, `DimDepartment`, `DimBranch`, `DimCostCentre`, and a dynamic DAX `DimDate` table).
* **Financial & Time Intelligence DAX:** Implemented accounting sign logic via `NaturalSignMultiplier`, alongside `SAMEPERIODLASTYEAR` measures for YoY Naira variance, YoY % growth, Gross Margin %, and Net Profit Margin %.

---

## Repository Contents
* `FinSight_Financial_Report.pbix` — Complete Power BI Desktop data model and interactive report
* `FinSight_Executive_Summary.docx` — Formal management narrative report
* `FinSight_Data.xlsx` — Raw financial ledger and dimension tables
* `images/` — Exported PNG visuals of the P&L Matrix and Executive Dashboard
