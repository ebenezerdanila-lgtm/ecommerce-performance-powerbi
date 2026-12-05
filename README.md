<div align="center">

# E-Commerce Sales, Inventory, and Fulfillment Performance BI Solution

**End-to-End Business Intelligence, Power Query Data Auditing & DAX KPI Modeling in Microsoft Power BI**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=000000)
![Power Query](https://img.shields.io/badge/Power_Query_ETL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX_Measures-0D0D1F?style=for-the-badge&logo=databricks&logoColor=A78BFA)
![Data Modeling](https://img.shields.io/badge/Star_Schema_(6_Tables)-4F46E5?style=for-the-badge)

[![Technical Report](https://img.shields.io/badge/Read_Full_Report-PDF-1E1B4B?style=for-the-badge&logo=adobeacrobatreader&logoColor=A78BFA)](./E-Commerce%20Sales,%20Inventory,%20and%20Fulfillment%20Performance%20Business%20Intelligence%20Solution.pdf)
[![Executive Deck](https://img.shields.io/badge/Executive_Slide_Deck-PDF-4F46E5?style=for-the-badge&logo=googleslides&logoColor=white)](./GROUP%205%20-%20STERLING%20MATRIX%20-%20BI.pdf)

</div>

---

## Executive Overview & Business Problem

Online retail leadership lacked a unified analytical view connecting **completed sales**, **estimated gross profit**, **order cancellation/return outcomes**, and **inventory record conditions** across six disconnected operational tables from the **TheLook E-Commerce** dataset.

Rather than treating raw records at face value, this solution enforces **strict grain alignment**, **documented data-quality governance**, and **lifecycle-accurate DAX denominators** to answer five core management questions across three decision-makers:
* **E-Commerce / Sales Manager:** Prioritize high-margin products and categories driving completed revenue.
* **Product & Inventory Manager:** Flag categories where high order-item demand diverges from unverified unsold inventory records before replenishment.
* **Operations / Fulfillment Manager:** Isolate product categories and distribution centers with elevated cancellation and return rates.

---

## Audited Headline KPIs

<table>
  <tr>
    <td align="center" width="33%">
      <h3>125,226</h3>
      <b>Total Orders</b><br/>
      <sub><code>DISTINCTCOUNT(Orders[order_id])</code></sub>
    </td>
    <td align="center" width="33%">
      <h3>$2,715,783.74</h3>
      <b>Completed Sales Value</b><br/>
      <sub><code>SUM(sale_price)</code> where <code>status = "Complete"</code></sub>
    </td>
    <td align="center" width="34%">
      <h3>$1,409,923.37</h3>
      <b>Estimated Gross Profit</b><br/>
      <sub><code>SUM(sale_price - cost)</code> (51.9% gross margin)</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>14.9%</h3>
      <b>Order Item Cancellation Rate</b><br/>
      <sub><code>Cancelled Items ÷ ALL Items × 100</code></sub>
    </td>
    <td align="center">
      <h3>28.6%</h3>
      <b>Order Item Return Rate</b><br/>
      <sub><code>Returned ÷ (Completed + Returned) × 100</code></sub>
    </td>
    <td align="center">
      <h3>308,946</h3>
      <b>Reported Unsold Inventory (Proxy)</b><br/>
      <sub><code>COUNTBLANK(Inventory[sold_at])</code> · <code>45,609</code> Completed Items</sub>
    </td>
  </tr>
</table>

---

## Interactive Dashboard Prototype

### Page 1 — Sales & Product Performance
Tracks time-series completed sales and estimated gross profit alongside top-10 SKU and category contributors with dynamic date slicing.

![Sales and Product Performance Dashboard](03_sales_product_dashboard.png)

### Page 2 — Inventory & Fulfillment Performance
Compares completed order-item volume against reported unsold inventory proxies by category and benchmarks cancellation and return rates across categories and distribution centers.

![Inventory and Fulfillment Performance Dashboard](04_inventory_fulfillment_dashboard.png)

---

## BI Architecture & Execution Methodology

### 6-Layer BI Solution Architecture
Follows a unidirectional analytical pipeline from immutable raw CSV extracts through Power Query transformations, a validated `1:*` star-schema model, DAX KPI measures, and stakeholder dashboards.

![Proposed BI Architecture](01_bi_architecture.png)

### 10-Step BI Delivery Roadmap
![BI Roadmap](02_bi_roadmap.png)

---

## Data Quality Audit & Governance Controls

All six source tables (`Customers`, `Orders`, `Order Items`, `Products`, `Inventory`, `Distribution Centers`) were profiled in **Power Query** while preserving raw CSV files unchanged:

| Audit Issue | Quality Dimension | Observed Evidence | Analytical Treatment & Governance Rule |
| :--- | :--- | :--- | :--- |
| **Order-Item Timestamp Anomalies** | Validity / Consistency | `35,065` `Order Items` rows had `shipped_at < created_at` (`0` cases in `Orders`). | Standardized all time-series filtering on `Orders[created_at]`; excluded item timestamps from duration metrics. |
| **Unverified Inventory Stock Proxy** | Accuracy / Timeliness | All `181,759` inventory IDs linked to `Order Items` had blank `sold_at` timestamps. | Classified blank `sold_at` strictly as **Reported Unsold Inventory Records** (proxy only), requiring physical ledger validation prior to restocking. |
| **Missing Descriptive Labels** | Completeness | `958` blank customer cities, `24` blank product brands, `2` blank product names. | Mapped missing attributes to `"Unknown"` reporting labels while preserving raw nulls for audit traceability. |
| **Duplicate Product Attributes** | Uniqueness / Consistency | `Inventory` duplicated category, brand, cost, and SKU fields from `Products`. | Enforced numeric PK/FK joins (`1:*` single-direction filtering) and designated `Products` as the sole master attribute source. |

---

## Key Findings & Actionable Recommendations

1. **Commercial Concentration:** **Outerwear & Coats** leads all categories (**$329,564.11** completed sales; **$183,017.18** estimated gross profit), followed by **Jeans** (**$314,433.31**) and **Sweaters** (**$216,189.71**). Top-performing SKU: *The North Face Apex Bionic Soft Shell Jacket – Men's* (**$7,224.00**).
2. **Fulfillment Exception Hotspots:** **Clothing Sets** recorded the highest combined exception rates (**30.8%** return rate; **16.0%** cancellation rate), followed by **Suits** (**30.4%** return rate) and **Accessories** (**15.7%** cancellation rate).
3. **Distribution Center Variance:** **Houston TX** generated the highest completed sales (**$386,081.88**), whereas **Port Authority NY/NJ** posted the highest cancellation rate (**15.4%**) and **New Orleans LA** recorded the highest return rate (**30.2%**).
4. **Inventory Reconciliation Priority:** **Intimates** (`22,879` unsold proxy records vs. `3,355` completed items) and **Jeans** (`21,557` vs. `3,143`) require stock-ledger verification before replenishment.

---

## Role & Team Attribution (Group 5 — Sterling Matrix, BSIS 4-B)

* **Ebenezer C. Danila — KPI & Documentation Lead:** Architected and validated the 6-KPI framework and lifecycle-aligned denominators (`Cancellation Rate` vs. `Return Rate`), verified table grain consistency across DAX measures, and led technical report synthesis and quality validation.
* **Team Contributions:** Cynthia Lene Sorilla *(Business Context, Stakeholder Matrix & Business Questions)* · Yasmine Kate Bolivar *(Data Profiling, Power Query ETL & Star-Schema Modeling)* · Ralph Victor Ilarde *(Power BI Visual Design & Interactive Slicers)*.
