# Bangladesh Sales Dashboard (Power BI)

An interactive Power BI dashboard analysing sales, profit, orders and returns across Bangladesh for 2024–2025, with year-over-year comparison.

![Dashboard – 2025, all regions](images/dashboard-2025-all-regions.png)

## Business Questions
- How did sales, profit and orders change in 2025 compared to 2024?
- Which customer segments and product subcategories drive the most value?
- Which regions and cities perform well — and where are problems hiding?

## Key Findings (2025)
- **Steady growth:** Sales reached **$323K (+8.15% YoY)**, profit **$47K (+8.17%)**, orders **311 (+7.61%)**. Profit margin held at about 14.6%.
- **Returns improved nationally:** Return rate fell to **10.93%**, down 41.49% compared to 2024.
- **East region is the problem area:** East had a **47.89% return rate** — about 4× the national rate — and its sales fell 1.48% YoY. This region needs a closer look at product quality and delivery.
- **Corporate** is the largest segment (38.69% of sales).
- **Laptops** and **Phones** are the most profitable subcategories.

![Dashboard – 2025, East region](images/dashboard-2025-east.png)

## Dashboard Features
- KPI cards: Total Sales, Total Profit, Total Orders, Return Rate — each with YoY growth and colour-coded trend arrows
- Monthly Sales vs Previous Year (line chart)
- Month-over-Month sales growth (column chart)
- Profit by city on a Bangladesh shape map
- Sales by customer segment and top 5 subcategories by profit
- Slicers: Region, Month, Year

## Data
- Source: Practice sales dataset (Bangladesh retail sample) used for learning — original source not recorded. Not real company data.
- Period: January 2024 – December 2025
- Tables: `Sales` (fact), `Returns`, `Dim_Calendar` (date table)

## Tools & Methods
- **Power BI Desktop** — data model with a dedicated date table
- **DAX** — measures for current year, previous year, YoY and MoM growth, return rate, and dynamic colour formatting (stored in a separate `Analysis` measure table)
- Saved in **Power BI Project (PBIP)** format so the data model and DAX measures can be read directly on GitHub

## Repository Structure
```
├── README.md
├── images/          # Dashboard screenshots
└── powerbi/
    ├── Bangladesh-Sales-Dashboard.pbix            # Open directly in Power BI Desktop
    ├── Bangladesh-Sales-Dashboard.pbip
    ├── Bangladesh-Sales-Dashboard.Report/
    └── Bangladesh-Sales-Dashboard.SemanticModel/  # DAX measures & model (TMDL)
```

## How to Open
Download `powerbi/Bangladesh-Sales-Dashboard.pbix` and open it in [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free).

## Author
**Tarik Aziz** — Data Analyst | Operations & Supply Chain
[LinkedIn](https://www.linkedin.com/in/tarik-aziz-data-analyst/)
