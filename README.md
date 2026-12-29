<div align="center">

# 📊 MIS Executive Reporting System — theLook eCommerce(Power BI)

### End-to-end daily, weekly & monthly MIS reporting, target tracking, SLA monitoring and exception reporting built on a continuously updated BigQuery eCommerce dataset — **refresh the report to see the latest daily data**, also built in **Microsoft Excel**

[![Tool](https://img.shields.io/badge/Tool-Power%20BI%20Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Source](https://img.shields.io/badge/Source-Google%20BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white)](#-data-source)
[![Data Model](https://img.shields.io/badge/Data%20Model-Snowflake%20Schema-blue?style=for-the-badge)](#️-data-model)
[![Data](https://img.shields.io/badge/Data-Live%20Source%20%7C%20Refresh%20for%20Latest-0F9D8A?style=for-the-badge)](#-live-data--refresh)
[![Excel](https://img.shields.io/badge/Also%20built%20in-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#-excel-version)
[![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)](#)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Download Project Power BI File](#-download-project-power-bi-file)
- [Live Data & Refresh](#-live-data--refresh)
- [Key Features](#-key-features)
- [Dashboard Preview](#️-dashboard-preview)
- [Excel Version](#-excel-version)
- [Data Source](#-data-source)
- [Data Model](#️-data-model)
- [Business Rules & Assumptions](#-business-rules--assumptions)
- [DAX Measures](#-dax-measures)
- [ETL / Data Transformation](#-etl--data-transformation)
- [Tech Stack](#️-tech-stack)
- [Repository Structure](#-repository-structure)
- [Business Problem](#-business-problem)
- [Key Findings (Summary)](#-key-findings-summary)
- [Detailed Findings](#-detailed-findings)
- [Validation](#-validation)
- [Recommendations](#-recommendations)
- [Limitations & Roadmap](#-limitations--roadmap)
- [Related Projects](#-related-projects)
- [Author](#-author)
- [License](#-license)

---

## 📌 Overview

This project is a **7-page interactive Power BI report** that simulates the day-to-day responsibilities of an **MIS Executive**: pulling data from a cloud warehouse, cleaning and modelling it, calculating KPIs, producing daily / weekly / monthly reports, tracking performance against targets, chasing pending orders and surfacing exceptions for management.

It is built on **theLook eCommerce**, a public dataset in Google BigQuery that is refreshed regularly. It is a **synthetic** dataset (a fictional online clothing retailer provided by the Looker team for practitioner testing), so the numbers illustrate reporting design and not real business results.

The report is connected to the BigQuery source, so it is a **live reporting system, not a one-time analysis**: click **Refresh - data & schema** and the latest daily data flows into every page (see [Live Data & Refresh](#-live-data--refresh)).

**The same MIS system was also rebuilt from scratch in Microsoft Excel** (Power Query, dynamic arrays, SUMIFS / COUNTIFS, pivot tables, slicers) with 9+ report sheets and a reconciliation sheet. See the [Excel Version](#-excel-version).

| | |
|---|---|
| 🗂️ **Order items** | 182,102 (refreshed 29 Dec 2026) |
| 💰 **Net revenue** | $8,183,003 (excludes cancelled and returned items) |
| 🧾 **Orders** | 125,491 |
| 👥 **Customers who ordered** | 80,245 (of 100,000 registered users) |
| 📦 **Products** | 29,120 |
| 🏭 **Distribution centres** | 10 |
| 📅 **Order dates** | 10 Jan 2019 – 31 Dec 2026 (the synthetic data includes dates after the refresh day) |

---

## 📥 Download Project Power BI File

The report file is shared through Google Drive because of its size.

👉 **[Download .pbix file](https://drive.google.com/file/d/1brK0oDoNifGSwUdeF5g-MdbQxYdwV2oV/view?usp=sharing)**

1. Click the link, then click the **Download** icon.
2. Open the file in **Power BI Desktop**.

---

## 🔄 Live Data & Refresh

The source dataset keeps updating, and the report is built to pick up that new data.

| Item | Detail |
|---|---|
| **Source** | `bigquery-public-data.thelook_ecommerce`, a public BigQuery dataset that is refreshed regularly |
| **Connection** | Google BigQuery connector in **Import mode** |
| **To see the latest daily data** | Click **Home → Refresh** in Power BI Desktop. New orders load and every page, KPI and chart updates |
| **Date table** | `Calendar` extends to today automatically (`TODAY()`), so new days appear without edits |
| **Ageing** | `Days in Processing` uses `UTCNOW()`, so the pending-order ageing and SLA breaches move forward every day |
| **Daily page** | Pick the latest date to see the newest day's Net Revenue, orders, cancellations and pending items |

**How a refresh works:**
1. BigQuery receives new and updated orders
2. Click **Refresh - data & schema** and Power Query re-runs the SQL statements, including the timestamp fix
3. Relationships, the calendar and all 35+ measures recalculate
4. Check the Daily and Weekly pages for the new latest day

> **Import mode, not DirectQuery:** the data is stored in the report and updated when you refresh. Publishing the report to the Power BI Service would allow a scheduled daily refresh. Because item statuses in this dataset change over time, past figures can shift slightly after a refresh.

---

## ✨ Key Features

- **7 report pages**: Daily, Weekly, Monthly, Targets, Pending, Exceptions and an Executive Dashboard, joined by a page navigator
- **35+ DAX measures**: core KPIs, time intelligence (MTD, WoW, MoM, YoY), target vs actual, SLA and exception measures
- **Target engine**: no targets exist in the data, so targets are generated as last year's revenue × (1 + growth), with the growth rate adjustable by a What-if parameter
- **SLA ageing**: pending orders bucketed by days in processing, with breach flags
- **Exception reporting**: categories above cancellation / return thresholds, plus data-integrity flags
- **Conditional formatting**: red / amber / green rules on target achievement, ageing and status
- **One theme across all pages**: 1280 × 720 canvas, "Navy & Teal" palette, Segoe UI
- **Refresh for the latest day**: the calendar, ageing and SLA logic move forward with every refresh
- **Validated against the source**: key KPIs reconciled to a direct BigQuery query (see [Validation](#-validation))
- **Also built in Excel**: the same KPIs and rules rebuilt as a formula-driven workbook (see [Excel Version](#-excel-version))

---

## 🖥️ Dashboard Preview

### 1️⃣ Daily
Single-day flash report: Net Revenue, Net Orders, Avg Order Value, MTD Revenue, Cancellation Rate and Pending Items; a 30-day revenue trend; Net Revenue by Category and by Distribution Center; Items by Status; Top 5 Products.

<img src="images/daily_mis_report.png" alt="Daily Page" width="100%">

### 2️⃣ Weekly
Monday-to-Sunday range selector with week-on-week growth, cancellation and return rates, and a 12-week trend.

<img src="images/weekly_mis_report.png" alt="Weekly Page" width="100%">

### 3️⃣ Monthly
Month dropdown with Net Revenue, Gross Margin %, MoM and YoY growth, and a 12-month trend against last year.

<img src="images/monthly_mis_report.png" alt="Monthly Page" width="100%">

### 4️⃣ Targets
Net Revenue vs Target by month, Target Achievement % by category and distribution centre, and a category variance table with red / amber / green rules. Target growth is adjustable.

<img src="images/target_vs_actual.png" alt="Targets Page" width="100%">

### 5️⃣ Pending
Operations view of orders still in Processing: ageing buckets, SLA breaches, pending items by category and distribution centre, and the oldest pending orders.

<img src="images/pending_orders_report.png" alt="Pending Page" width="100%">

### 6️⃣ Exceptions
Exception-first page: categories above the cancellation / return thresholds, a 60-day revenue trend with average line, and orders with inconsistent dates.

<img src="images/exceptions_report.png" alt="Exceptions Page" width="100%">

### 7️⃣ Dashboard
One-page executive view: six headline KPIs, Net Revenue vs Target for 12 months, category and distribution-centre splits, order status mix and top products.

<img src="images/dashboard.png" alt="Executive Dashboard" width="100%">

---

## 📗 Excel Version

After the Power BI report, the **same MIS system was rebuilt from scratch in Microsoft Excel**, with every step written into a playbook for revision and interviews. It uses the same dataset, the same business rules and the same KPI definitions, so the two versions tell the same story with different tools.

| | **Power BI version** | **Excel version** |
|---|---|---|
| **Data source** | Live BigQuery connection (Import mode) | CSV exports from BigQuery, loaded with Power Query |
| **Logic** | 35+ DAX measures | `SUMIFS`, `COUNTIFS`, `XLOOKUP`, dynamic arrays (`UNIQUE`, `SORT`, `FILTER`, `SEQUENCE`, `LET`) |
| **Pages / sheets** | 7 report pages | 9+ sheets: Daily, Weekly, Monthly, Targets, Pending, Exceptions, Pivot, Dashboard, Checks |
| **Interactivity** | Slicers, page navigator, What-if parameter | Month dropdown, slicers, timeline, input cells for target growth and threshold |
| **Refresh** | Home → Refresh | Replace the 3 CSVs, then Data → Refresh All |
| **Latest day** | Calendar and ageing follow `TODAY()` / `UTCNOW()` | `Report_Date` follows `MAX(order_date)` in the data |
| **Validation** | Matched against a direct BigQuery query | A **Checks** sheet with 7 reconciliations and an ALL PASS flag |
| **Link** | You are here | 🔗 [excel-mis-executive-reporting-system](https://github.com/shivanand-Mathapati-Analyst/excel-mis-executive-reporting-system) |

**Excel highlights (report date 19 Dec 2026):** net revenue of **$8,028,539** all time, **$378,857** in Nov 2026 (MoM +20.5%, YoY +123.7%), **36,450 items pending** worth **$2.16M**, and **7 of 7 reconciliation checks passing**.

> The two versions were exported at different times, and item statuses in the source change over time, so row counts and totals differ slightly between them. The business rules and formulas are the same.

---

## 🌐 Data Source

| Item | Detail |
|---|---|
| Dataset | `bigquery-public-data.thelook_ecommerce` (Google Looker team, Google Cloud Marketplace) |
| Nature | **Synthetic**: a fictional clothing retailer, production-shaped, provided for testing and evaluation |
| Refresh | Updated regularly. Power BI refreshed 29 Dec 2026; latest order timestamp 31 Dec 2026 |
| Tables used | `order_items`, `orders`, `products`, `inventory_items`, `users`, `distribution_centers` |
| Table not used | `events` (about 2.4M web-clickstream rows; not needed for operations MIS) |

| Table | Rows (refresh 29 Dec 2026) |
|---|---:|
| order_items | 182,102 |
| orders | 125,491 |
| products | 29,120 |
| inventory_items | 491,927 |
| users | 100,000 |
| distribution_centers | 10 |

Item statuses: `Shipped`, `Complete`, `Processing`, `Cancelled`, `Returned`.

---

## 🗃️ Data Model & Relationships

The project follows a **Snowflake Schema**, with `order_items` serving as the central fact table and multiple dimension tables providing contextual information for analytical reporting.

A DAX-generated `Calendar` table acts as the dedicated date dimension, supporting time-intelligence calculations, trend analysis, and period-over-period comparisons.

![Power BI Snowflake Data Model](images/datamodel.png)

### Relationship Structure

The model follows a one-to-many relationship structure, with dimension tables filtering the central fact table through single-direction cross-filtering.

| One-side (Dimension) | Many-side (Fact) | Relationship |
|---|---|---|
| `orders[order_id]` | `order_items[order_id]` | 1 : * |
| `products[id]` | `order_items[product_id]` | 1 : * |
| `users[id]` | `order_items[user_id]` | 1 : * |
| `inventory_items[id]` | `order_items[inventory_item_id]` | 1 : * |
| `distribution_centers[id]` | `products[distribution_center_id]` | 1 : * |
| `Calendar[Date]` | `order_items[Order_Date]` | 1 : * |

**Cross-filter direction:** Single direction across all relationships.

### Table Structure & Purpose

| Table | Classification | Purpose |
|---|---|---|
| `order_items` | **Fact** | Central transaction table containing item-level sales, order statuses, timestamps, and sale prices. |
| `orders` | Dimension | Stores order creation, shipping, delivery, and return information. |
| `products` | Dimension | Contains product attributes, brand, category, department, cost, and distribution center. |
| `users` | Dimension | Stores customer demographics and geographical information. |
| `inventory_items` | Dimension | Contains inventory records, product details, and acquisition costs. |
| `distribution_centers` | Dimension | Stores warehouse information, geographical coordinates, and center names. |
| `Calendar` | Date Dimension | Supports daily, weekly, monthly, and year-over-year analysis. |
| `Target Growth` | What-If Parameter | Controls the target growth rate (0–50%), with a default value of 10%. |
| `_Measures` | Measure Table | Centralizes and organizes DAX measures. |

### Calculated Columns & Data Preparation

| Table | Calculated Column | Purpose |
|---|---|---|
| `order_items` | `Order_Date` | Extracts the order date for calendar-based analysis. |
| `order_items` | `Days in Processing` | Calculates order-item processing duration in days. |
| `order_items` | `Processing Days Bucket` | Groups processing durations into reporting categories. |
| `order_items` | `Processing Days Bucket Sort Order` | Maintains the correct chronological order of processing buckets. |
| `order_items` | `Negative Margin Flag` | Identifies transactions where sale price is lower than product cost. |
| `order_items` | `Date Error Flag` | Identifies invalid or inconsistent date records. |
| `Calendar` | `Week_Start` | Identifies the starting date of each week. |
| `Calendar` | `Weeks Ago` | Calculates the relative number of weeks from the current week. |
| `Calendar` | `Month_Year` | Creates a month-year label, sorted by `Month_Start`. |

### Calendar Table Configuration

The `Calendar` table was generated using DAX with the following configuration:

- **Start Date:** 1 January of the earliest order year.
- **End Date:** The later of the last order date and the current date.
- **Date Table:** Marked as the official date table in Power BI.
- **Sorting:** `Month_Year` sorted by `Month_Start`.
- **Time Intelligence:** Supports daily, weekly, monthly, and year-over-year analysis.
---

## 📏 Business Rules & Assumptions

The dataset has no targets, SLA rules or thresholds, so the following are **assumptions made for this project**. In a real engagement they would come from management.

| Rule | Definition |
|---|---|
| Net items / net revenue | Items with status `Shipped`, `Complete` or `Processing`; Cancelled and Returned are excluded |
| Cancellation rate | Cancelled items ÷ all items |
| Return rate | Returned items ÷ (Shipped + Complete + Returned) |
| Pending | Items with status `Processing` |
| SLA | A Processing item must ship within **3 days**; older items are SLA breaches |
| Target | Same period last year × (1 + growth); growth default **10%** |
| Exception threshold | Category cancellation or return rate above **16%** (about 1 percentage point above the company average) |
| Time zone | Source timestamps are UTC; ageing uses `UTCNOW()` |

---

## 🧮 DAX Measures

A sample of the 35+ measures (click the triangles):

<details>
<summary><strong>📌 Core KPIs</strong></summary>

```dax
Gross Revenue = SUM(order_items[sale_price])

Net Revenue =
CALCULATE(
    SUM(order_items[sale_price]),
    order_items[status] IN {"Shipped", "Complete", "Processing"}
)

Net Items =
CALCULATE(COUNT(order_items[id]), order_items[status] IN {"Shipped", "Complete", "Processing"})

Net Orders =
CALCULATE(DISTINCTCOUNT(order_items[order_id]), order_items[status] IN {"Shipped", "Complete", "Processing"})

Avg Order Value = DIVIDE([Net Revenue], [Net Orders], 0)

Cancellation Rate = DIVIDE([Cancelled Items], [Total Items], 0)

Return Rate =
DIVIDE(
    [Returned Items],
    CALCULATE(COUNT(order_items[id]), order_items[status] IN {"Shipped", "Complete", "Returned"}),
    0
)
```
</details>

<details>
<summary><strong>💹 Margin (row-level cost)</strong></summary>

```dax
Total Cost =
SUMX(
    FILTER(order_items, order_items[status] IN {"Shipped", "Complete", "Processing"}),
    RELATED(inventory_items[cost])
)

Gross Margin = [Net Revenue] - [Total Cost]

Gross Margin % = DIVIDE([Gross Margin], [Net Revenue], 0)
```

> Cost is calculated row by row because filters flow from `inventory_items` to `order_items`, not the reverse.
</details>

<details>
<summary><strong>📅 Time Intelligence</strong></summary>

```dax
MTD Revenue = TOTALMTD([Net Revenue], 'Calendar'[Date])

Net Revenue Last Week = CALCULATE([Net Revenue], DATEADD('Calendar'[Date], -7, DAY))

Net Revenue Last Month = CALCULATE([Net Revenue], DATEADD('Calendar'[Date], -1, MONTH))

Net Revenue Last Year = CALCULATE([Net Revenue], SAMEPERIODLASTYEAR('Calendar'[Date]))

WoW Growth % = DIVIDE([Net Revenue] - [Net Revenue Last Week], [Net Revenue Last Week])

MoM Growth % = DIVIDE([Net Revenue] - [Net Revenue Last Month], [Net Revenue Last Month])

YoY Growth % = DIVIDE([Net Revenue] - [Net Revenue Last Year], [Net Revenue Last Year])

Avg Daily Revenue = DIVIDE([Net Revenue], DISTINCTCOUNT('Calendar'[Date]))
```
</details>

<details>
<summary><strong>🎯 Target vs Actual</strong></summary>

```dax
Target = [Net Revenue Last Year] * (1 + 'Target Growth'[Target Growth Value])

Variance = [Net Revenue] - [Target]

Target Achievement % = DIVIDE([Net Revenue], [Target])
```
</details>

<details>
<summary><strong>⏳ Pending Orders & SLA</strong></summary>

```dax
Days in Processing (calculated column) =
IF(
    order_items[status] = "Processing",
    DATEDIFF(order_items[created_at], UTCNOW(), DAY),
    BLANK()
)

Processing Days Bucket (calculated column) =
SWITCH(
    TRUE(),
    ISBLANK(order_items[Days in Processing]), BLANK(),
    order_items[Days in Processing] <= 2, "0-2 days",
    order_items[Days in Processing] <= 5, "3-5 days",
    order_items[Days in Processing] <= 10, "6-10 days",
    order_items[Days in Processing] <= 30, "11-30 days",
    order_items[Days in Processing] <= 90, "31-90 days",
    order_items[Days in Processing] <= 365, "91-365 days",
    "Over 1 year"
)

SLA Breaches = CALCULATE(COUNT(order_items[id]), order_items[Days in Processing] > 3)

SLA Breach % = DIVIDE([SLA Breaches], [Pending Items])
```
</details>

<details>
<summary><strong>🚨 Exceptions</strong></summary>

```dax
Negative Margin Flag (calculated column) =
IF(order_items[sale_price] < RELATED(inventory_items[cost]), 1, 0)

Date Error Flag (calculated column) =
IF(
    (NOT(ISBLANK(order_items[shipped_at])) && order_items[shipped_at] < order_items[created_at])
    || (NOT(ISBLANK(order_items[delivered_at])) && order_items[delivered_at] < order_items[shipped_at]),
    1, 0
)

High Cancellation Categories =
COUNTROWS(FILTER(VALUES(products[category]), [Cancellation Rate] > 0.16))

High Return Categories =
COUNTROWS(FILTER(VALUES(products[category]), [Return Rate] > 0.16))
```
</details>

<details>
<summary><strong>📆 Calendar Table</strong></summary>

```dax
Calendar =
VAR FirstDate = DATE(YEAR(MIN(order_items[created_at])), 1, 1)
VAR LastFact = MAX(order_items[created_at])
VAR LastDate = MAX(DATE(YEAR(LastFact), MONTH(LastFact), DAY(LastFact)), TODAY())
RETURN
ADDCOLUMNS(
    CALENDAR(FirstDate, LastDate),
    "Year", YEAR([Date]),
    "Quarter", "Q-" & QUARTER([Date]),
    "Month_No", MONTH([Date]),
    "Month_Name", FORMAT([Date], "MMM"),
    "Month_Year", FORMAT([Date], "MMM YYYY"),
    "Month_Start", EOMONTH([Date], -1) + 1,
    "Week_No", WEEKNUM([Date], 2),
    "Week_Start", [Date] - WEEKDAY([Date], 2) + 1,
    "Day_Name", FORMAT([Date], "DDD")
)
```
</details>

---

## 🔄 ETL / Data Transformation

Data is loaded from BigQuery in **Import mode** and cleaned in **Power Query**:

- Six tables loaded with the Google BigQuery connector (the `events` table is excluded)
- **Timestamp fix:** the connector failed to convert many `TIMESTAMP` values (`DataFormat.Error: Could not convert DateTime value`). Each date column is therefore formatted as text in the BigQuery SQL statement and converted to Date/Time in Power Query
- Null product names and brands replaced with `Unknown Product` / `Unknown Brand` (rows kept, because they carry sales)
- Unneeded columns (such as geography objects) excluded in the SQL statement
- Data types set explicitly; key columns validated with column quality and profiling

<details>
<summary><strong>Example SQL statement used for order_items</strong></summary>

```sql
SELECT id, order_id, user_id, product_id, inventory_item_id, status,
  FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', created_at)   AS created_at,
  FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', shipped_at)   AS shipped_at,
  FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', delivered_at) AS delivered_at,
  FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', returned_at)  AS returned_at,
  sale_price
FROM `bigquery-public-data.thelook_ecommerce.order_items`
```
</details>

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Google BigQuery** | Source data warehouse (public dataset) |
| **Power BI Desktop** | Report authoring, data modelling, visualisation |
| **Power Query (M)** | Data cleaning and transformation |
| **DAX** | Measures, calculated columns, calendar table, time intelligence |
| **Microsoft Excel** | Phase 2: the same system rebuilt with Power Query, dynamic arrays, SUMIFS / COUNTIFS, PivotTables and slicers |

---

## 📁 Repository Structure

```
MIS-Executive-Reporting-System/
│
├── dashboard/
│   └── MIS_PowerBI_Project.pbix
├── images/
│   ├── daily_mis_report.png
│   ├── weekly_mis_report.png
│   ├── monthly_mis_report.png
│   ├── target_vs_actual.png
│   ├── pending_orders.png
│   ├── exceptions_report.png
│   ├── dashboard.png
│   └── datamodel.png
└── README.md
```

---

## 🧩 Business Problem

> **Business question:** *"Management needs one reporting layer to monitor daily performance, review weekly and monthly results, track performance against target, chase pending orders and see exceptions before they become problems."*

The report answers this with a daily flash, weekly and monthly reviews, a target-vs-actual engine, an SLA-based pending-order tracker and an exception page.

---

## 📈 Key Findings (Summary)

*Data refreshed 29 Dec 2026. Figures can change between refreshes.*

- **Revenue:** net revenue is **$8,183,003** in total. **November 2026** reached **$348,889**, up **16.0%** on October and **125.2%** on November 2025
- **Margin:** November gross margin was **$181,259 (52.0%)**; **no item** was sold below its inventory cost
- **Target:** against the assumed target (last year +10%), November achieved **204.7%**, a variance of +$178,448
- **Weekly:** 21–27 Dec delivered **$269,782**, up **153.6%** on 14–20 Dec, with an average order value of $72.97
- **Order mix:** **15.0%** of all items are cancelled and **15.3%** of shipped/complete/returned items come back
- **Pending backlog:** **36,590** items are in Processing, worth **$2.20M**; **22,077 (about 60%) have been Processing for over a year**
- **SLA:** **35,401** pending items (**96.8%**) are older than 3 days
- **Top performers:** Houston TX is the top distribution centre ($1,179,857) and Outerwear & Coats is the top category ($994,614)
- **Category exceptions:** at a 16% threshold, **2 categories** are above on cancellations and **3** on returns
- **Data integrity:** **36,032 items (19.8%)** have a date error
- **Open item:** daily net revenue climbed to **$82,513** on 27 Dec; the cause is not yet explained

---

## 🔍 Detailed Findings

### 🔴 Finding 1: A large, very old Processing backlog

| Ageing bucket | Pending items | Pending revenue |
|---|---:|---:|
| 0-2 days | 749 | $46,678 |
| 3-5 days | 566 | $33,091 |
| 6-10 days | 416 | $26,137 |
| 11-30 days | 1,156 | $69,239 |
| 31-90 days | 2,751 | $164,184 |
| 91-365 days | 8,856 | $539,712 |
| Over 1 year | 22,096 | $1,323,099 |
| **Total** | **36,590** | **$2,202,141** |

Average time in Processing is about **718 days**, and the oldest item is **2,906 days** (about 8 years) old. Chicago IL holds the most pending items (4,895) and Intimates is the largest category (2,636). This is partly a characteristic of the synthetic data.

### 🔴 Finding 2: Inconsistent dates in the source

**36,032** items are flagged by `Date Error Flag`, such as items shipped before they were created. Exclude them from any dispatch-time KPI.

### 🔴 Finding 3: A few categories stand out

| Measure | Categories above 16% | Range across all 26 |
|---|---|---|
| Cancellation rate | Jumpsuits & Rompers (16.58%), Clothing Sets (16.49%) | 13.77% – 16.58% |
| Return rate | Suits (18.08%), Jumpsuits & Rompers (17.33%), Outerwear & Coats (16.37%) | 12.71% – 18.08% |

### 🟡 Finding 4: Unexplained revenue acceleration (open)

Net revenue was $90,570 (7–13 Dec), $106,398 (14–20 Dec) and $269,782 (21–27 Dec). The cause has not been established, so it is logged as an open exception.

### 🟢 Finding 5: Pricing is clean

No item was sold below its inventory cost.

---

## ✅ Validation

*These checks were run on the November 2026 snapshots. They have not been repeated on the 29 Dec refresh, and past figures have changed since then.*

| Check | Result |
|---|---|
| Gross revenue vs BigQuery (14 Nov 2026 snapshot) | Matched (about $10.80M) |
| Item counts and status counts vs BigQuery | Matched at load |
| **Oct 2026 net revenue and net orders: Power BI vs a direct BigQuery query (21 Nov 2026)** | **$358,227 and 4,354: exact match** |
| Weekly trend vs weekly card (9–15 Nov 2026) | Matched after replacing Power BI "calendar weeks" (Sunday start) with a Monday-based `Weeks Ago` filter |
| Growth measures | Week-on-week and month-on-month values cross-checked against the prior period's value |

---

## 💡 Recommendations

These are suggested actions based on the findings. Targets, SLA days and thresholds are the project's own assumptions.

| # | Recommendation | Finding addressed |
|---|---|---|
| 1 | Review the **22,096 items older than one year** in Processing: confirm whether they should be shipped, cancelled or closed, and assign an owner | Finding 1 |
| 2 | Set an **aged-order cut-off** (for example, escalate anything over 30 days) and review the Pending page weekly | Finding 1 |
| 3 | Add **date-sequence validation** at source (created ≤ shipped ≤ delivered) and exclude flagged records from dispatch-time KPIs | Finding 2 |
| 4 | Review the **categories above 16%** for cancellations and returns, starting with product descriptions, sizing and stock availability | Finding 3 |
| 5 | **Trace the revenue spike** (late Dec 2026) to its source before using the latest weeks as a performance benchmark | Finding 4 |
| 6 | Replace the assumed **10% growth target** with management-approved targets per category and distribution centre | Targets |
| 7 | Keep **Net Revenue vs Target** and **Pending Items by age** as paired weekly KPIs, so volume growth and operational backlog are read together | Overall |

---

## 🚧 Limitations & Roadmap

**Limitations**
- Synthetic data: absolute values are not real business results
- Targets, SLA days and thresholds are assumptions
- Import mode: the report updates when you click Refresh, with no scheduled or incremental refresh yet
- Past-month figures can shift between refreshes because item statuses change
- The date inconsistencies and the revenue spike have not been traced to a root cause

**Phase 2 (completed): Excel version**
- Power Query loads, helper columns and cost joined at export
- Daily, weekly and monthly reports with `SUMIFS`, `COUNTIFS`, `SUMPRODUCT`, `FILTER`, `SORT`, `UNIQUE`
- Target, pending and exception reports, pivot with slicers and timeline, and a KPI dashboard
- A Checks sheet reconciling the reports with the source


---

## 🔗 Related Projects

### 📦 Superstore Sales Analysis: Sample Superstore dataset

| Project | Tool | Link |
|---|---|---|
| 📊 Superstore Sales Analysis | Power BI | [powerbi-sales-analysis-project](https://github.com/shivanand-Mathapati-Analyst/powerbi-sales-analysis-project) |
| 📗 Superstore Sales Analysis | Excel | [excel-superstore-sales-analysis](https://github.com/shivanand-Mathapati-Analyst/excel-superstore-sales-analysis) |
| 🗄️ Superstore Sales Analysis | SQL Server | [sql-superstore-sales-analysis](https://github.com/shivanand-Mathapati-Analyst/sql-superstore-sales-analysis) |

### 🛒 Customer Segmentation (RFM Analysis): UK Online Retail dataset

| Project | Tool | Link |
|---|---|---|
| 📗 Customer Segmentation Analysis | Excel | [excel-customer-segmentation-analysis](https://github.com/shivanand-Mathapati-Analyst/excel-customer-segmentation-analysis) |
| 📊 Customer Segmentation Analysis | Power BI | [powerbi-customer-segmentation-analysis](https://github.com/shivanand-Mathapati-Analyst/powerbi-customer-segmentation-analysis) |
| 🗄️ Customer Segmentation Analysis | SQL Server | [sql-customer-segmentation-analysis](https://github.com/shivanand-Mathapati-Analyst/sql-customer-segmentation-analysis) |

### 🛒 MIS Executive Reporting System: theLook eCommerce

| Project | Tool | Link |
|---|---|---|
| 📗 MIS Executive Reporting System | Excel | [excel-mis-executive-reporting-system](https://github.com/shivanand-Mathapati-Analyst/excel-mis-executive-reporting-system) |
| 📊 MIS Executive Reporting System | Power BI | You are here |

### 👥 HR Analytics: Employee Attrition, Workforce & Compensation Analysis

| Project | Tool | Link |
|---|---|---|
| 👥 HR Analytics: Attrition, Workforce & Compensation | SQL Server + Power BI | [hr-attrition-analytics-sql-powerbi](https://github.com/shivanand-Mathapati-Analyst/hr-attrition-analytics-sql-powerbi) |

---

## 👤 Author

**Shivanand S Mathapati**

- 💼 LinkedIn: [shivanand-s-mathapati](https://www.linkedin.com/in/shivanand-s-mathapati/)
- ✉️ Email: shivanandmathapati350@gmail.com
- 🐙 GitHub: [shivanand-Mathapati-Analyst](https://github.com/shivanand-Mathapati-Analyst)

---

## 📄 License

This project is licensed under the **MIT License**. You are free to use the report structure and DAX patterns for your own learning or portfolio projects. See [LICENSE](LICENSE) for details.

---

<div align="center">

⭐ **If you found this project useful, consider giving it a star!** ⭐

</div>
