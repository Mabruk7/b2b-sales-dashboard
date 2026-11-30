# B2B Marketing & Sales Performance Dashboard (Tableau)

A Tableau dashboard analysing US sales of an IT services firm: 8,399 orders from January 2009 to December 2012.

## Contents

| Path | Description |
|---|---|
| `workbook/B2B_Sales_Performance.twbx` | Packaged Tableau workbook (data extract included) |
| `data/sales_us.csv` | The underlying dataset, exported from the extract |

Open the `.twbx` in Tableau Desktop or the free Tableau Public / Tableau Reader.

## Dashboard

- **KPIs:** Total Revenue, Average Wage Margin, Average Days to Complete
- **Revenue by State:** filled map; click a state to filter the whole dashboard
- **Revenue by Product Line:** category and sub-category bars, coloured by margin
- **Monthly Trend:** monthly revenue alongside average days to complete

## Key findings

- **$29.26M revenue**, 55.8% average wage margin, 2.03 average days to complete.
- **Revenue is flat:** $7.32M (2009), $7.35M (2010), $7.03M (2011), $7.56M (2012).
- **Development drives revenue** (56%), followed by Consulting (26%) and Training (18%).
- **Margin depends on what is sold:** Consulting earns 59.4% and Training 51.1%. Training bills $125/hr against $145–150/hr for the others, with similar wage costs.
- **Regions differ in size, not margin:** Central has 32% of revenue, but margin is about 56% everywhere.
- **Customer risk is low:** the top 10 of 100 companies make only 17% of revenue.
- **Discounts (average 5%) show no relationship** with deal size, margin or delivery time.

## Possible improvements

- Add month-over-month and year-over-year comparisons to the KPIs
- Use the median (or exclude outliers) for days to complete; a few 19–92-day jobs skew the average
- Use a billings-weighted margin (57.1%) instead of averaging each row's margin
- Add consultant, sector and date filters

## Tools

Tableau Desktop 2026.1
