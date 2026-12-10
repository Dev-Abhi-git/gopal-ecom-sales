# 📊 Gopal Ecommerce Sales Dashboard — Interactive Business Intelligence & Profitability Analytics

> **An end-to-end Microsoft Power BI analytics solution that transforms raw relational e-commerce order logs into executive KPIs, monthly profitability trends, sub-category margin rankings, and customer payment intelligence.**

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data Modeling](https://img.shields.io/badge/Modeling-Star%20%2F%20Relational%20Schema-0078D4?style=for-the-badge)](#3-data-source--extraction-process-etl)
[![DAX](https://img.shields.io/badge/DAX-Calculated%20Metrics-107C41?style=for-the-badge)](#3-data-source--extraction-process-etl)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/Dev-Abhi-git/gopal-ecom-sales)

![Gopal Ecommerce Sales Dashboard Preview](./assets/gopal-ecommerce-sales-dashboard.png)
*(Tip: Upload your dashboard screenshot to an `assets/` folder in your repository as `gopal-ecommerce-sales-dashboard.png` so recruiters see your visuals immediately.)*

---

## 1. Project Overview, Headline & Purpose

### Project Headline
**Gopal Ecommerce Sales Dashboard: End-to-End Retail Revenue, Net Profit Margin & Customer Payment Behavior Analytics in Power BI**

### Executive Summary
The **Gopal Ecommerce Sales Dashboard** (`Gopal ecom sales dashboad.pbit`) is a single-page, modern dark-themed interactive Business Intelligence report engineered in **Microsoft Power BI Desktop**. It integrates multi-table e-commerce order headers (`Orders.csv`) and line-item financial transactions (`Details.csv`) into a unified relational data model to evaluate **Total Sales (`Amount`)**, **Total Profit (`Profit`)**, **Total Units Sold (`Quantity`)**, and **Average Order Value (`AOV`)** across product categories, sub-categories, payment modes, and monthly timelines.

### Why This Dashboard Was Built (Purpose)
* **Replace Manual Spreadsheet Reporting:** Automate static CSV reporting into a self-service, interactive visual decision-making tool.
* **Separate Top-Line Revenue from Bottom-Line Profit:** Empower category managers and executives to see which product lines generate true net profit versus high unit volume with low or negative margins.
* **Deliver Interview- & Stakeholder-Ready Insights:** Provide a clean, intuitive layout where any user can slice performance by month, product category, sub-category, or checkout payment method in one click.

---

## 2. Business Problems Solved

Prior to building this BI solution, raw transactional data was split across disconnected flat files, creating four critical operational bottlenecks:

1. **Siloed Order & Financial Records:** Customer location attributes (`CustomerName`, `State`, `City`) and `Order Date` were stored in `Orders.csv`, while financial figures (`Amount`, `Profit`, `Quantity`, `PaymentMode`) lived separately in `Details.csv`—making multi-dimensional analysis slow and error-prone.
2. **Hidden Margin Leakage in High-Volume Sub-Categories:** Looking only at sales volume hid low-profit or loss-making sub-categories. By applying dynamic red-to-blue conditional formatting (`#F24646` to `#118DFF`) on profit charts, underperforming segments are flagged immediately.
3. **Lack of Unit Economics (`AOV`):** The source dataset had no standardized per-unit/per-order monetization metric, preventing quick comparison of basket value across categories.
4. **Unmonitored Seasonality & Checkout Preferences:** Leadership lacked clear month-over-month profit trend visibility and payment mode share (`COD`, `UPI`, `Card`, `EMI`) needed for inventory planning and checkout optimization.

---

## 3. Data Source & Extraction Process (ETL)

### Data Sources
The model ingests two structured relational CSV datasets:

| Table Name | Role in Model | Key Columns & Data Types | Description |
| :--- | :--- | :--- | :--- |
| **`Orders.csv`** | Dimension / Header Table | `Order ID` *(Text, PK)*, `Order Date` *(Date)*, `CustomerName` *(Text)*, `State` *(Text)*, `City` *(Text)* | Captures order-level metadata, customer identity, geographic location, and order timestamp. |
| **`Details.csv`** | Fact / Transaction Table | `Order ID` *(Text, FK)*, `Amount` *(Int64)*, `Profit` *(Int64)*, `Quantity` *(Int64)*, `Category` *(Text)*, `Sub-Category` *(Text)*, `PaymentMode` *(Text)*, `AOV` *(Calculated)* | Captures granular line-item revenue, net profit/loss, unit count, product hierarchy, and payment method. |

### Step-by-Step Data Extraction & Transformation (Power Query M & DAX)
1. **Data Extraction:** Connected Power BI Desktop to local CSV files (`Orders.csv` and `Details.csv`) via **Power Query (`Csv.Document` / `File.Contents`)** using comma delimiters and Windows-1252 encoding.
2. **Header Promotion & Data Type Enforcement:** Used `Table.PromoteHeaders` and `Table.TransformColumnTypes` to standardize column names and enforce strict data types (`Text` for keys/categories, `Date` for `Order Date`, and `Int64` whole numbers for `Amount`, `Profit`, and `Quantity`).
3. **Relational Data Modeling:** Built a **One-to-Many (`1:*`)** relationship linking `Orders[Order ID]` $\rightarrow$ `Details[Order ID]` with single-direction cross-filtering so date hierarchies and customer geography accurately filter transaction metrics.
4. **Feature Engineering (DAX):** Added a calculated column **`AOV`** (`Details[Amount] / Details[Quantity]`) to track average revenue generated per unit/item across every product line and payment mode.

---

## 4. Tech Stack & Tools Used

* **Business Intelligence & Reporting:** Microsoft Power BI Desktop (`Fluent2` base theme + custom dark-gradient visual styling)
* **ETL & Data Wrangling:** Power Query Editor (M Language)
* **Data Modeling & Analytics:** Relational Schema Design (`1:*` Cardinality) & DAX (Data Analysis Expressions)
* **Data Storage Format:** Structured Relational CSV Datasets (`Orders.csv` & `Details.csv`)
* **Version Control & Portfolio Hosting:** Git & GitHub (`.pbit` Power BI Template artifact)

---

## 5. Key Dashboard Features & Visual Highlights

* **4 Executive KPI Summary Cards:**
  * **Total Sales (`Sum of Amount`):** Displays total gross e-commerce revenue.
  * **Total Profit (`Sum of Profit`):** Highlights net bottom-line profitability.
  * **Total Quantity (`Sum of Quantity`):** Tracks total volume of units sold.
  * **Average Order Value (`AOV`):** Monitors average revenue per unit/order item.
* **Monthly Profit Trend (`Profit by Month` — Clustered Column Chart):**
  * Leverages Power BI's built-in `Order Date` hierarchy (`Month`) with dynamic conditional color scaling to spotlight seasonal profit peaks and dips.
* **Sub-Category Profitability Ranking (`Profit by Sub-Category` — Horizontal Bar Chart):**
  * Ranks every product sub-category by net profit using a red-to-blue gradient (`#F24646` low/negative profit $\rightarrow$ `#118DFF` top profit) for instant margin diagnostics.
* **Product Category Volume Mix (`Quantity by Category` — Donut Chart):**
  * Visualizes unit volume share across **Clothing**, **Electronics**, and **Furniture**.
* **Customer Payment Mode Breakdown (`Quantity by PaymentMode` — Donut Chart):**
  * Shows order volume distribution across checkout payment options to guide payment gateway and incentive strategies.
* **Interactive Cross-Filtering:**
  * Selecting any bar, column, or donut slice dynamically filters all KPI cards and companion visuals across the canvas in real time.

---

## 6. Test Case Scenarios & Quality Validation

Before finalizing the report, the following end-to-end validation test cases were executed:

| Test ID | Validation Area | Test Scenario | Expected Outcome | Result |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Schema & Data Types** | Load `Orders.csv` and `Details.csv` via Power Query. | `Order Date` parses as Date; `Amount`, `Profit`, and `Quantity` load as `Int64` with zero null/type errors. | ✅ Passed |
| **TC-02** | **Relational Integrity** | Validate `1:*` join on `Orders[Order ID]` $\rightarrow$ `Details[Order ID]`. | Every transaction maps cleanly with no duplicate inflation or orphaned rows. | ✅ Passed |
| **TC-03** | **KPI Reconciliation** | Compare KPI card totals against raw CSV column sums. | `Sum of Amount`, `Sum of Profit`, and `Sum of Quantity` match source CSV totals 100%. | ✅ Passed |
| **TC-04** | **Cross-Visual Slicing** | Click individual categories, months, and payment modes. | All 4 KPI cards and 4 charts update accurately and instantaneously. | ✅ Passed |
| **TC-05** | **Conditional Formatting** | Inspect profit gradient across sub-categories and months. | Low/negative profit items shift toward red (`#F24646`); high-profit items render blue (`#118DFF`). | ✅ Passed |

---

## 7. Business Utilization & Real-World Impact

Decision-makers and e-commerce teams can use this dashboard to drive measurable business outcomes:
* **Margin-Driven Inventory & Pricing:** Reallocate ad spend toward top-performing sub-categories while renegotiating vendor costs or adjusting pricing on low-margin items.
* **Seasonal Campaign Planning:** Time promotional discounts and stock replenishment around peak profitability months identified in the *Profit by Month* chart.
* **Checkout & Payment Optimization:** Promote high-converting payment methods and reduce return/cancellation risk on Cash-on-Delivery orders.
* **Faster Executive Reviews:** Cut weekly manual reporting time by giving stakeholders an interactive, single-screen performance view.

---

## 8. How to Clone, Open & Run This Project Locally

### Step 1: Clone the GitHub Repository
Open your terminal or command prompt and run:
```bash
git clone https://github.com/Dev-Abhi-git/gopal-ecom-sales.git
cd gopal-ecom-sales
```
*(Alternatively, visit [https://github.com/Dev-Abhi-git/gopal-ecom-sales](https://github.com/Dev-Abhi-git/gopal-ecom-sales) and click **Code $\rightarrow$ Download ZIP**.)*

### Step 2: Open in Microsoft Power BI Desktop
1. Launch **Microsoft Power BI Desktop** on your Windows machine.
2. Open **`Gopal ecom sales dashboad.pbit`** from the cloned project folder.

### Step 3: Point to Your Local CSV Files (If Prompted)
1. Because `.pbit` is a Power BI Template file, Power BI may prompt you for the local path to **`Orders.csv`** and **`Details.csv`**.
2. Browse to the folder where your CSV datasets are saved (or go to **Transform data $\rightarrow$ Data source settings**), select both files, and click **Load / Refresh** to populate all visuals.

---

## 9. Author & Portfolio Links

* **Developer:** Abhijit (`Dev-Abhi-git`)
* **Project Repository:** [https://github.com/Dev-Abhi-git/gopal-ecom-sales](https://github.com/Dev-Abhi-git/gopal-ecom-sales)
* **Core Skills Demonstrated:** Power BI Desktop, Power Query (M), DAX, Relational Data Modeling, KPI Design, Conditional Formatting, Business Analytics
