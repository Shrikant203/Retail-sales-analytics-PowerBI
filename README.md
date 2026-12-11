# Retail Sales & Customer Performance Analysis | Power BI

An interactive 6-page Power BI report for a multi-store retailer. It tracks sales, profit, customers, products, delivery and returns, and compares 2026 with 2025.

![Overview page](screenshots/01-overview.png)

---

## Business problem

A retailer with 100 stores across 5 regions needs one place to answer:

- How are sales and profit doing compared with last year and with target?
- Which products, stores and sales reps drive revenue?
- Who are our customers, and do they come back?
- Which categories earn the best margins, and what is running out of stock?
- Are orders delivered quickly, and what gets returned?

## Key findings (2026 vs 2025)

1. **Sales were 9.27M, down 1.1%.** Orders grew 0.8%, but the average order value fell 1.8%, so customers are buying slightly less per order.
2. **The West region brings 41% of sales (3.8M)**; East brings only 0.5M.
3. **Office Supplies and Furniture** sell the most and have the best margins (26.5% and 23.9%).
4. **Only 43% of orders arrive within 3 days.** Deliveries are spread evenly from 1 to 7 days, and every ship mode averages 4.0 days, so paying for faster shipping doesn't help.
5. **7.5% of orders are returned** (308.9K refunded). Laptops and Gaming have the highest return rates (about 8.1%).
6. **221 stock items are below their reorder level**, the most in Gaming (31).

**Recommendations:** look into why premium shipping is no faster than standard; review packaging and quality checks for Laptops and Gaming, since "Damaged" is the most common return reason overall (35%); and use the low-stock list to plan reorders for Gaming and Cameras first.

## Report pages

| Page | Question it answers | Highlights |
|---|---|---|
| Overview | How is the business doing vs last year? | 6 KPI cards with ▲/▼ vs previous year, sales vs last year, sales vs target, category scorecard with sparklines |
| Sales | Where, what and through whom do we sell? | Top 10 products, top 10 stores, top sales reps, payment methods, busiest day of the week |
| Customers | Who buys, and do they come back? | New vs returning customers, age group and gender, top cities, top 10 customers |
| Products | Which products earn, and are they in stock? | Sales vs margin by category, sales by brand, low-stock products |
| Operations | Are orders delivered fast, and what comes back? | Delivery time trend, orders by days to deliver, returns by reason and category |
| About | What the report covers and what it found | Dataset summary, data model, key findings |

| | |
|---|---|
| ![Sales](screenshots/02-sales.png) | ![Customers](screenshots/03-customers.png) |
| ![Products](screenshots/04-products.png) | ![Operations](screenshots/05-operations.png) |

## Dataset

Synthetic retail data generated with AI for practice: **14 tables, about 20,000 orders, 4,926 customers, 1,500 products and 100 stores, Jan 2025 – Dec 2026.** 2025 is the baseline year, so year-on-year comparisons start in 2026.

## Data preparation (Power Query)

- Fixed data types, for example sales amounts stored as text that had to be converted to numbers before they could be summed
- Moved all date columns to the Jan 2025 – Dec 2026 period and kept every table inside that range
- Built a dedicated Calendar table and marked it as the date table, with Auto date/time turned off
- Added helper columns: age groups, stock status (Low stock / OK), days to deliver, short month and weekday names with correct sort order
- Removed tables the report did not use

## Data model

Star schema with **Sales** as the fact table. Calendar, Customers, Products, Stores and Employees filter it; Payments, Shipping and Returns link to it by OrderID; Inventory links to Products. Targets are matched to the Calendar on year and month.

![Data model](screenshots/data-model.png)

## DAX highlights

About 30 measures, organised by table. A few examples:

```DAX
-- Same period last year, and year-on-year change shown as ▲ 1.2% / ▼ 1.1%
Sales PY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Calendar'[Date] ) )
Sales YoY % = DIVIDE ( [Total Sales] - [Sales PY], [Sales PY] )
-- format string: ▲ 0.0%;▼ 0.0%;0.0%

-- Monthly targets matched to the Calendar on Year + Month (no physical relationship needed)
Target Sales =
CALCULATE (
    SUM ( Targets[TargetSales] ),
    TREATAS ( SUMMARIZE ( 'Calendar', 'Calendar'[Year], 'Calendar'[Month] ), Targets[Year], Targets[Month] )
)

-- Customers whose first-ever order falls in the selected period
New Customers =
VAR PeriodStart = MIN ( 'Calendar'[Date] )
RETURN
    COUNTROWS (
        FILTER (
            VALUES ( Sales[CustomerID] ),
            CALCULATE ( MIN ( Sales[OrderDate] ), ALL ( 'Calendar' ) ) >= PeriodStart
        )
    )

-- Average delivery time calculated from ship and delivery dates
Avg Delivery Days = AVERAGEX ( Shipping, DATEDIFF ( Shipping[ShipDate], Shipping[DeliveryDate], DAY ) )
```

## Features

- Page navigation menu, synced Year / Category / Region slicers on every analysis page
- Reset button on each page (bookmark) that returns to the default view
- KPI cards with green/red year-on-year indicators
- Matrix with sparklines, data bars and heat-map formatting
- Custom JSON theme and page background for a consistent look

## Tools

Power BI Desktop · Power Query · DAX · data modelling (star schema)

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
2. Download `Retail_Sales_Analytics.pbix` and open it. The data is already inside the file.
3. To refresh from the CSV files: download the `dataset` folder, then in Power BI go to **Home > Transform data > Data source settings > Change Source** and point each file to your copy.

## Repository structure

```
├── README.md
├── Retail_Sales_Analytics.pbix
├── dataset/          CSV files used by the report
├── screenshots/      one image per report page + data model
└── theme/            retail-analytics-theme.json
```

## Author

**Shrikant Nagare**: aspiring Data Analyst
LinkedIn: [add your profile link]
