# E-Commerce Sales, Inventory & Fulfillment Performance BI Solution

An end-to-end Business Intelligence and data auditing solution built in **Microsoft Power BI (Power Query & DAX)** to evaluate commercial performance, gross profit contribution, order cancellation/return exceptions, and inventory anomalies across **$2.72M in completed sales**.

## Executive Overview & Business Questions
1. **Commercial Performance:** How are total orders, completed sales value, and estimated gross profit trending over time?
2. **Product Prioritization:** Which products and categories generate the highest completed sales value and estimated gross profit?
3. **Inventory Audit:** How do completed order items compare against reported unsold inventory records across categories?
4. **Fulfillment Exceptions:** Which product categories exhibit abnormal order cancellation and return rates?
5. **Distribution Center Comparison:** How do sales volume, cancellations, and returns vary across product-associated distribution centers?

## Star-Schema Data Architecture
Engineered a validated **6-table dimensional model** using numeric primary/foreign keys and single-direction `1:*` filtering:
- **Fact / Transactional Tables:** `Orders` (per order), `Order Items` (per line item), `Inventory` (308,946 inventory item records)
- **Dimension / Lookup Tables:** `Customers`, `Products`, `Distribution Centers`

## Validated DAX KPIs
| KPI | Formula Logic | Business Purpose |
| :--- | :--- | :--- |
| **Total Orders** | `DISTINCTCOUNT(Orders[order_id])` | Tracks order volume per period |
| **Completed Sales Value** | `SUM(sale_price)` where `status = "Complete"` | Measures finalized revenue ($2.72M) |
| **Estimated Gross Profit** | `SUM(sale_price - cost)` where `status = "Complete"` | Evaluates product margin contribution |
| **Order Item Cancellation Rate** | `Cancelled Items ÷ ALL Items × 100` | Captures lifecycle-wide drop-offs |
| **Order Item Return Rate** | `Returned ÷ (Completed + Returned) × 100` | Flags post-sale return outliers (up to 30.8%) |
| **Reported Unsold Inventory** | `COUNTBLANK(Inventory[sold_at])` | Audits unlinked inventory rows (181,759 proxy records) |

## Data Quality Audit & Governance
- **Timestamp Integrity:** Identified **35,065 order-item records** where shipping preceded order creation; standardized timing analysis on authoritative `Orders` timestamps.
- **Inventory Proxy Controls:** Documented **181,759 unlinked `sold_at` blanks** out of 308,946 inventory rows as non-balance dataset proxies requiring physical ledger verification prior to replenishment.
- **Key & Label Standardization:** Enforced numeric ID joins and mapped missing descriptive attributes (`958` cities, `24` brands, `2` product names) to `"Unknown"` labels without altering raw source records.

## Tech Stack
- **BI & Modeling:** Microsoft Power BI Desktop, Power Query (M), DAX
- **Methodology:** Kimball Star-Schema Modeling, Data Quality Auditing, KPI Governance
