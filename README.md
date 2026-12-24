# India Retail — End-to-End Data Visualization Project (Excel)

## Project overview
A portfolio case study analyzing **5,000 synthetic retail order lines** spanning 2023–2025. It demonstrates data profiling, cleaning, metric engineering, Excel dashboard design, chart-based analysis, business interpretation and documentation.

> **Data disclaimer:** All records are synthetic and generated for this portfolio exercise. They do not represent an actual company, customer, store or transaction.

## Business questions
- How do revenue and profit change by month and quarter?
- Which categories, products and regions contribute most?
- How do sales channels and customer segments compare?
- Which discount bands are associated with stronger or weaker profitability?
- Which payment methods are most used?

## Main deliverables
- `India_Retail_End_to_End_Visualization_Project.xlsx` — full Excel workbook with executive dashboard, dropdown filters, KPI cards, charts, analysis tabs, raw/cleaned data, data dictionary, quality log, insights and methodology.
- `retail_orders_raw.csv` — raw data with seeded data-quality issues.
- `retail_orders_clean.csv` — cleaned analysis dataset.
- `visuals/` — supporting chart exports.
- `Executive_Dashboard_Preview.pdf` — dashboard preview.

## Cleaning and validation
Raw data includes missing Region and Customer_ID values, zero quantities and discount values above 50%.
- Missing Region and Customer_ID values are labelled `Unknown`.
- Rows with non-positive quantity, discounts outside 0–50%, non-positive unit price or missing category are excluded.
- Gross Sales and Net Revenue are recalculated.
- Month and year fields are derived from transaction date.
- Cost and profit use the synthetic cost basis supplied by the data generator.

## Metric definitions
- **Gross Sales** = Quantity × Unit Price
- **Net Revenue** = Gross Sales × (1 − Discount Rate)
- **Profit** = Net Revenue − Simulated Cost
- **Profit Margin** = Total Profit ÷ Total Net Revenue
- **Order Lines** = number of transaction rows; not necessarily unique customer baskets

## Snapshot (cleaned data)
- Valid rows: 4,978
- Excluded rows: 22
- Net revenue: ₹53,805,070
- Profit: ₹13,735,751
- Aggregate profit margin: 25.5%

## Tools
Microsoft Excel (tables, formulas, data validation), Python, pandas, NumPy and matplotlib.

## Resume-ready project description
**India Retail Sales & Profitability Analytics | Excel, Python, Data Visualization**
- Analyzed 5,000 synthetic retail order lines across a three-year period.
- Cleaned and validated transaction data, documented quality rules and engineered revenue, profit and margin metrics.
- Built an Excel executive dashboard with KPI cards, dropdown filters and visual breakdowns by month, category, region, channel and product.
- Communicated business insights and recommendations while documenting assumptions and data limitations.

## Note
This repository is being populated. The complete workbook, CSV datasets, PDF preview and chart image files are intended to be added as separate files/folders.
