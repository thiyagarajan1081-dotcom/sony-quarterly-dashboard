# Sony Group Quarterly Performance Dashboard

A one-page dashboard built in **Looker Studio** for a business analytics assignment. It shows Sony Group's quarterly sales and operating income, profit mix by business segment, product category sales, and PlayStation trends.

> Independent student project. Not affiliated with or endorsed by Sony.

## Live dashboard

[Open the dashboard in Looker Studio](https://datastudio.google.com/reporting/afd7f8f2-e453-472d-99f2-f1f501ce1ff4)

![Dashboard screenshot](dashboard.png)

## What the dashboard shows

Latest quarter in the data: **Q2 FY2026 (July to September 2026)**. Amounts are in billions of yen.

| Measure | Value |
|---|---|
| Sales | 3,429.4 |
| Operating income | 622.3 |
| Operating margin | 18.1% (622.3 / 3,429.4) |
| Net income | 449.6 |

Other views on the page:

- Sales and operating income by quarter (combo chart)
- Operating income by segment across quarters (stacked columns)
- Q2 FY2026 profit mix across the five segments (donut)
- FY2025 sales by product category (bar)
- PS5 shipments, this year vs last year (columns)

## Data files

All files are in the `data/` folder. Each one is a tab in the Google Sheet that feeds the dashboard.

| File | Contents |
|---|---|
| `sony_quarterly_group.csv` | Group sales, operating income and net income by fiscal quarter |
| `sony_quarterly_segments.csv` | Sales and operating income by segment and quarter |
| `sony_playstation_quarterly_kpis.csv` | PS5 shipments, software units, monthly active users |
| `sony_product_category_sales.csv` | Sales by product category |
| `sony_products.csv` | Product lines with segment and a headline fact |
| `sony_company_timeline.csv` | Company milestones from 1946 |

Every row has a `confidence` and a `source_note` column.

## Important notes on data quality

- **Sony does not publish monthly financials.** The dashboard uses fiscal quarters. Sony's fiscal year ends on 31 March, so Q2 FY2026 means July to September 2026.
- **Derived figure:** Q1 FY2025 is calculated (full-year total minus the other three quarters). It is not a reported number.
- **Needs verification:** Q3 FY2025 group figures come from a news article.
- **Missing data:** Q1 FY2026 group totals are not included, and some segment quarters are partial.
- **Lower confidence:** FY2025 product category figures come from a third-party summary and should be checked against Sony's own filings.
- **Mixed accounting bases:** older periods include Financial Services and recent ones show continuing operations. The `basis` column says which applies.
- Segment sales do not add up to group sales (for example, 3,466.0 vs 3,429.4 in Q2 FY2026) because of intersegment and corporate items. This is my reading and is not confirmed.

## How it was built

1. Collected quarterly results from Sony's results filings and news reports.
2. Cleaned the data into CSV files, adding a `quarter_end` date so quarters sort correctly.
3. Imported each CSV into a Google Sheet as a separate tab.
4. Connected each tab to Looker Studio as a data source.
5. Created a calculated field for operating margin: `SUM(operating_income_yen_bn) / SUM(sales_yen_bn)`. Margins are calculated from totals, not averaged across segments.
6. Built a single 1400 x 900 page with scorecards, charts and a notes strip.

## Sources

- Sony Group Corporation results filings (Form 6-K on SEC EDGAR) and results presentations
- News coverage of Sony's quarterly results (clearly noted per row in `source_note`)

Please check figures against Sony's official filings before reusing them. Company names and trademarks belong to their owners.

## Author

Thiyagarajan M S | M S Ramaiah Institute Of Technology | www.linkedin.com/in/thiyagarajanms
