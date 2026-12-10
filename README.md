# 📊 Gopal Ecommerce Sales Dashboard — Interactive Business Intelligence & Profitability Analysis

> **An end-to-end Power BI analytics solution transforming raw relational e-commerce order and transaction logs into executive KPIs, monthly profitability trends, category mix insights, and payment preference intelligence.**

![Dashboard Preview](./assets/gopal-ecommerce-sales-dashboard.png)
*(Replace this path with a high-resolution screenshot of your Power BI dashboard)*

---

## 1. Project Overview & Purpose

### Project Headline
**Gopal Ecommerce Sales Dashboard: End-to-End Retail Revenue, Profit Margin & Order Behavior Analytics in Power BI**

### Short Description
The **Gopal Ecommerce Sales Dashboard** is a single-page, dark-themed interactive Business Intelligence report built in Microsoft Power BI. It consolidates multi-table e-commerce order headers and line-item transaction details into a unified relational data model to track **Total Sales Amount**, **Total Profit**, **Total Quantity Sold**, and **Average Order Value (AOV)** across product categories, sub-categories, payment modes, and calendar months.

### Purpose
The core objective of this project is to eliminate manual spreadsheet reporting and give stakeholders, category managers, and interviewers an instant, drillable view of:
* Which product categories and sub-categories actually drive net **profit** versus high-volume **revenue**.
* How profitability fluctuates month-over-month across the order timeline.
* How customers prefer to pay (e.g., COD, UPI, Credit/Debit Card, EMI) and how payment behavior correlates with order volume.

---

## 2. Business Problems Solved

Before building this dashboard, raw transactional records were split across disconnected CSV exports (`Orders.csv` and `Details.csv`), creating several operational blind spots:

1. **Fragmented Order & Financial Data:** Customer geography (`State`, `City`) and `Order Date` lived in a separate order-header file from item-level `Amount`, `Profit`, `Quantity`, and `PaymentMode`, making cross-dimensional analysis slow and error-prone.
2. **Revenue vs. Profitability Blind Spot:** High unit sales in certain sub-categories were masking thin or negative profit margins—requiring visual conditional formatting (red-to-blue profit gradient) to immediately flag loss-making or low-margin sub-categories.
3. **Lack of Standardized Unit Economics:** Raw data lacked a built-in per-unit/per-order value metric (`AOV`), preventing quick evaluation of basket size performance.
4. **Unmonitored Seasonality & Payment Friction:** Decision-makers lacked visibility into monthly profit dips/peaks and customer payment mode distribution needed to optimize inventory and checkout incentives.

---

## 3. Data Source & Extraction Process (ETL)

### Data Sources
The project is powered by a two-table relational e-commerce dataset stored in CSV format:
1. **`Orders.csv` (Dimension / Header Table — 5 Columns):**
   * `Order ID` *(Text — Primary Key)*
   * `Order Date` *(Date — linked to Power BI's built-in Date Hierarchy)*
   * `CustomerName` *(Text)*
   * `State` *(Text)*
   * `City` *(Text)*
2. **`Details.csv` (Fact / Line-Item Table — 7 Source Columns + 1 Calculated Column):**
   * `Order ID` *(Text — Foreign Key)*
   * `Amount` *(Whole Number — Gross Sales Revenue)*
   * `Profit` *(Whole Number — Net Profit/Loss)*
   * `Quantity` *(Whole Number — Units Sold)*
   * `Category` *(Text — e.g., Clothing, Electronics, Furniture)*
   * `Sub-Category` *(Text — granular product lines)*
   * `PaymentMode` *(Text — checkout payment method)*

### How Data Was Extracted & Transformed (Power Query M)
1. **Data Extraction:** Ingested local structured flat files (`Orders.csv` and `Details.csv`) into Power BI Desktop using the **Power Query (`Csv.Document` / `File.Contents`)** connector with comma delimiters and Windows-1252 encoding.
2. **Header Promotion & Schema Standardization:** Applied `Table.PromoteHeaders` to clean column headers and `Table.TransformColumnTypes` to enforce strict data types (`type text` for IDs/categories, `type date` for `Order Date`, and `Int64.Type` for `Amount`, `Profit`, and `Quantity`).
3. **Data Modeling & Cardinality:** Established a **One-to-Many (`1:*`)** relational join between `Orders[Order ID]` and `Details[Order ID]` with single-direction cross-filtering so date and customer attributes slice transaction metrics accurately.
4. **Feature Engineering (DAX):** Created a calculated column **`AOV`** (`Details[Amount] / Details[Quantity]`) to evaluate average revenue per unit/item across categories and orders.

---

## 4. Tech Stack & Tools Used

* **BI & Data Visualization:** Microsoft Power BI Desktop (`Fluent2` base theme + custom dark-gradient canvas design)
* **ETL & Data Preparation:** Power Query Editor (M Language)
* **Data Modeling & Calculations:** Relational Star/Snowflake Schema Modeling & DAX (Data Analysis Expressions)
* **Source Data Format:** Relational CSV Datasets (`Orders.csv`, `Details.csv`)
* **Version Control & Portfolio Hosting:** Git & GitHub (`.pbix` / `.pbit` report artifacts)

---

## 5. Key Dashboard Features & Visual Highlights

* **Executive KPI Summary Cards (4 Cards):**
  * **Total Sales (`Sum of Amount`):** Tracks overall top-line e-commerce revenue.
  * **Total Profit (`Sum of Profit`):** Highlights net bottom-line earnings.
  * **Total Quantity (`Sum of Quantity`):** Measures total unit movement across all orders.
  * **Average Order Value (`AOV`):** Tracks average transaction/item monetization.
* **Monthly Profitability Trend (`Profit by Month` — Clustered Column Chart):**
  * Uses the `Order Date` hierarchy (`Month`) with a dynamic red-to-blue gradient fill rule to spotlight seasonal profit peaks and underperforming months.
* **Sub-Category Profit Ranking (`Profit by Sub-Category` — Horizontal Bar Chart):**
  * Ranks product sub-categories in descending order of profit with conditional gradient coloring (`#F24646` low/negative profit to `#118DFF` high profit) so management can spot winners and margin leaks at a glance.
* **Category Volume Breakdown (`Quantity by Category` — Donut Chart):**
  * Displays percentage share and total units sold across **Clothing**, **Electronics**, and **Furniture**.
* **Payment Mode Distribution (`Quantity by PaymentMode` — Donut Chart):**
  * Breaks down order volume share across payment methods to inform checkout UX and payment gateway partnerships.
* **Full Cross-Filtering & Interactive Slicing:**
  * Clicking any month, category, sub-category, or payment mode dynamically cross-filters all KPI cards and adjacent charts in real time.

---

## 6. Test Case Scenarios & Validation

To verify accuracy and production readiness before publishing, the following validation test cases were executed:

| Test Case ID | Scenario / Check | Expected Behavior | Status |
| :--- | :--- | :--- | :--- |
| **TC-01** | **Data Type & Null Integrity** | `Order Date` parses cleanly as Date; `Amount`, `Profit`, and `Quantity` load as `Int64` with zero conversion errors. | ✅ Passed |
| **TC-02** | **Relational Join Accuracy** | `Orders[Order ID]` maps cleanly to `Details[Order ID]` without orphan records inflating or dropping totals. | ✅ Passed |
| **TC-03** | **KPI Reconciliation** | Power BI KPI card totals (`Sum of Amount`, `Sum of Profit`, `Sum of Quantity`) match raw CSV column sums 100%. | ✅ Passed |
| **TC-04** | **Cross-Visual Filtering** | Selecting a specific category (e.g., *Electronics*) or month dynamically updates KPI cards, sub-category bars, and payment donuts. | ✅ Passed |
| **TC-05** | **Conditional Formatting Logic** | Sub-categories and months with lower/negative profit render toward the red spectrum (`#F24646`), while high-profit items render blue (`#118DFF`). | ✅ Passed |

---

## 7. Business Utilization & Actionable Impact

Organizations and e-commerce managers can directly utilize this dashboard to:
* **Optimize Product Mix:** Double down on marketing and inventory for high-margin sub-categories while renegotiating supplier costs or repricing low-margin items.
* **Time Promotional Campaigns:** Align flash sales and ad spend with high-converting months identified in the *Profit by Month* trend chart.
* **Streamline Checkout Strategy:** Offer targeted discounts or seamless UX on top-performing payment modes (and reduce Cash-on-Delivery return risk where applicable).
* **Accelerate Executive Reporting:** Replace static weekly Excel summaries with a self-service interactive dashboard.

---

## 8. How to Run This Project Locally

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/Dev-Abhi-git/gopal-ecom-sales/blob/main/Gopal%20ecom%20sales%20dashboad.pbit](https://github.com/Dev-Abhi-git/gopal-ecom-sales/blob/main/Gopal%20ecom%20sales%20dashboad.pbit)
