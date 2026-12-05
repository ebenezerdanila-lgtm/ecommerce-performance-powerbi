# E-Commerce Sales, Inventory, and Fulfillment Performance BI Solution

An end-to-end Business Intelligence and data-quality auditing prototype built in **Microsoft Power BI (Power Query & DAX)** using the **TheLook E-Commerce** dataset (6 relational tables) to guide commercial prioritization, inventory review, and fulfillment investigation across **$2.72M in completed sales**.

> **Project Artifacts:** [![Technical Report](https://img.shields.io/badge/Read_Full_Report-PDF-1E1B4B?style=for-the-badge&logo=adobeacrobatreader&logoColor=A78BFA)](./Technical_Report.pdf)
[![Executive Deck](https://img.shields.io/badge/Executive_Slide_Deck-PDF-4F46E5?style=for-the-badge&logo=googleslides&logoColor=white)](./Presentation_Deck.pdf)
---

## Dashboard Prototype Previews

### Page 1 — Sales & Product Performance
![Sales and Product Performance Dashboard](03_sales_product_dashboard.png)

### Page 2 — Inventory & Fulfillment Performance
![Inventory and Fulfillment Performance Dashboard](04_inventory_fulfillment_dashboard.png)

---

## Executive Snapshot & Headline KPIs
| KPI | Audited Value | Formula / DAX Logic | Primary Stakeholder |
| :--- | :--- | :--- | :--- |
| **Total Orders** | **125,226** | `DISTINCTCOUNT(Orders[order_id])` | E-Commerce / Sales Manager |
| **Completed Sales Value** | **$2,715,783.74** | `SUM(sale_price)` where `status = "Complete"` | E-Commerce / Sales Manager |
| **Estimated Gross Profit** | **$1,409,923.37** | `SUM(sale_price - cost)` where `status = "Complete"` | E-Commerce / Sales Manager |
| **Order Item Cancellation Rate** | **14.9%** | `Cancelled Items ÷ ALL Items × 100` | Operations / Fulfillment Manager |
| **Order Item Return Rate** | **28.6%** | `Returned ÷ (Completed + Returned) × 100` | Operations / Fulfillment Manager |
| **Reported Unsold Inventory** | **308,946** *(181,759 linked proxy)* | `COUNTBLANK(Inventory[sold_at])` | Product & Inventory Manager |
| **Completed Order Items** *(Supporting)* | **45,609** | `DISTINCTCOUNT(Order Items[id])` where `status = "Complete"` | Product & Inventory Manager |

---

## BI Architecture & Execution Workflow

### 6-Layer BI Architecture
![Proposed BI Architecture](01_bi_architecture.jpg)

### 10-Step BI Roadmap
![BI Roadmap](02_bi_roadmap.png)

---

## Data Quality Audit & Governance Controls
Before modeling in Power BI, all 6 source tables (`Customers`, `Orders`, `Order Items`, `Products`, `Inventory`, `Distribution Centers`) were profiled in **Power Query** while preserving raw CSV files unchanged:

1. **Order-Item Timestamp Anomalies (`35,065` records):** Detected 35,065 `Order Items` records where `shipped_at` preceded `created_at` (while `Orders` had `0` anomalies). Standardized all time-series slicing on `Orders[created_at]`.
2. **Inventory Proxy Governance (`181,759` blank `sold_at` records):** Confirmed that `sold_at` blanks represent a dataset proxy rather than a live warehouse ledger; enforced explicit proxy labeling so replenishment decisions require physical stock verification.
3. **Missing Descriptive Labels (`958` cities, `24` brands, `2` product names):** Mapped missing attributes to `"Unknown"` reporting labels without altering raw source fields.
4. **Key Integrity & Normalization:** Enforced numeric primary/foreign keys (`1:*` single-direction filtering) and removed redundant product attributes from `Inventory` in favor of `Products` as the authoritative master table.

---

## Key Analytical Findings & Actionable Recommendations
- **Commercial Concentration:** **Outerwear & Coats** leads all categories with **$329,564.11** in completed sales and **$183,017.18** in estimated gross profit, followed by **Jeans** ($314,433.31 sales) and **Sweaters** ($216,189.71 sales). Top SKU: *The North Face Apex Bionic Soft Shell Jacket – Men's* (**$7,224.00**).
- **Fulfillment Exceptions:** **Clothing Sets** recorded the highest combined exception rates (**30.8%** return rate; **16.0%** cancellation rate), followed by **Suits** (**30.4%** return rate) and **Accessories** (**15.7%** cancellation rate).
- **Distribution Center Comparison:** **Houston TX** led completed sales (**$386,081.88**), while **Port Authority NY/NJ** showed the highest cancellation rate (**15.4%**) and **New Orleans LA** posted the highest return rate (**30.2%**).
- **Inventory Review Flags:** **Intimates** (`22,879` unsold proxy records vs. `3,355` completed items) and **Jeans** (`21,557` vs. `3,143`) warrant targeted inventory-record reconciliation before restocking.

---

## My Role & Team Attribution (Group 5 — Sterling Matrix, BSIS 4-B)
- **Ebenezer C. Danila (KPI & Documentation Lead):** Designed and validated the 6-KPI framework and lifecycle denominators (`Cancellation` vs. `Return` rate), enforced grain alignment across all DAX measures, and led technical report architecture and consistency validation.
- **Team Contributions:** Cynthia Lene Sorilla (Business Analysis & Stakeholder Requirements) · Yasmine Kate Bolivar (Data Profiling, Power Query & Star-Schema Modeling) · Ralph Victor Ilarde (Power BI Visuals & Interactive Slicers).
