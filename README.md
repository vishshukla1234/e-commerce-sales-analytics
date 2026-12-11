# E-Commerce Sales Analysis Dashboard (Power BI)

An interactive Power BI dashboard that analyzes e-commerce sales and profit across states, product categories, customers, payment modes and time periods. It is built from two related CSV datasets (Orders and Details).

![Dashboard Preview]([Screenshot%2026-12-11%231433.png](https://github.com/vishshukla1234/e-commerce-sales-analytics/blob/c74e85e3448dd2f81265e4e09c724dc0c4f63df5/Screenshot%202026-12-11%20231433.png))

---

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Data Model](#data-model)
- [Tools & Skills Used](#tools--skills-used)
- [DAX Measures](#dax-measures)
- [Dashboard Features](#dashboard-features)
- [Key Insights](#key-insights)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)
- [Future Improvements](#future-improvements)

---

## Project Overview

The goal of this project is to turn raw e-commerce transaction data into a clear, interactive report that helps answer business questions such as:

- Which states and customers generate the most revenue?
- Which product categories and sub-categories are the most profitable?
- How does profit change month to month?
- Which payment modes do customers prefer?

## Dataset

The project uses two CSV files covering orders placed in the calendar year 2018.

### `Orders.csv` (500 rows)
| Column | Description |
|---|---|
| Order ID | Unique identifier for each order (primary key) |
| Order Date | Date the order was placed (DD-MM-YYYY) |
| CustomerName | Name of the customer |
| State | State the order was shipped to |
| City | City the order was shipped to |

### `Details.csv` (1,500 rows)
| Column | Description |
|---|---|
| Order ID | Links each line item to an order (foreign key) |
| Amount | Sales amount of the line item |
| Profit | Profit (or loss) on the line item |
| Quantity | Number of units sold |
| Category | Product category (Electronics, Furniture, Clothing) |
| Sub-Category | Product sub-category (e.g. Printers, Bookcases, Saree) |
| PaymentMode | Payment method (COD, UPI, EMI, Credit Card, Debit Card) |

## Data Model

The two tables are connected through **Order ID** with a one-to-many relationship. Each order in `Orders` can have multiple line items in `Details`.

```
Orders (1) ───────< Details (*)
  Order ID            Order ID
```

## Tools & Skills Used

- **Power BI Desktop** for report design and visualization
- **Power Query** for data loading, cleaning and transformation
- **Data Modeling** for relationships between tables
- **DAX** for calculated measures and KPIs
- **Conditional formatting, slicers and interactive visuals**

## DAX Measures

```dax
Total Amount = SUM(Details[Amount])

Total Profit = SUM(Details[Profit])

Total Quantity = SUM(Details[Quantity])

AOV = DIVIDE(SUM(Details[Amount]), DISTINCTCOUNT(Orders[Order ID]))
```

> **Note:** AOV (Average Order Value) is total sales divided by the number of distinct orders. Dividing Amount by Quantity gives average price per unit, which is a different metric.

## Dashboard Features

**KPI Cards**
- Sum of Amount
- Sum of Profit
- Sum of Quantity
- Average Order Value (AOV)

**Visuals**
| Visual | Purpose |
|---|---|
| Bar chart: Amount by State | Compare revenue across states |
| Donut chart: Quantity by Category | Show category mix |
| Column chart: Profit by Month | Track profit trends and spot loss-making months |
| Column chart: Amount by CustomerName | Identify top customers |
| Donut chart: Quantity by PaymentMode | Understand payment preferences |
| Bar chart: Profit by Sub-Category | Find the most profitable products |

**Interactivity**
- Quarter slicer (Qtr 1 to Qtr 4)
- Additional dropdown slicer
- Cross-filtering between all visuals
- Conditional formatting that highlights the lowest or negative values in red

## Key Insights

- **Maharashtra** is the top state by sales, followed by Madhya Pradesh.
- **Clothing** accounts for the largest share of units sold (about 63%).
- **COD** is the most used payment mode (about 44% of units).
- **Profit is uneven across the year.** May, July, September and December show losses, while January, February, March and November perform strongly.
- **Printers** and **Bookcases** are the most profitable sub-categories.

## How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If the data does not load, go to **Home → Transform data → Data source settings** and point the sources to the local `Orders.csv` and `Details.csv` files.
4. Use the slicers and click on any visual to explore the data interactively.

## Repository Structure

```
├── data/
│   ├── Orders.csv
│   └── Details.csv
├── Screenshot 2026-12-11 231433.png
├── E-Commerce-Sales-Dashboard.pbix
└── README.md
```

## Future Improvements

- Add a date table and time-intelligence measures (YoY, MoM growth)
- Add profit margin % as a KPI
- Add a drill-through page for customer-level analysis
- Publish the report to Power BI Service and schedule data refresh

---

## Author

**Your Name**
[LinkedIn]([https://linkedin.com/in/your-profile](https://www.linkedin.com/in/vishal-shukla-986016348/)) | [GitHub](https://github.com/vishshukla1234)
