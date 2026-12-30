# US industry benchmarks

Profit margins, payroll, rent, marketing, cash and other figures for 74 US industries, as CSV files. They come from the IRS, the Census Bureau, the Bureau of Labor Statistics and other US agencies. Every row names its source.

Compiled by [Sumlino](https://sumlino.app/industry-benchmarks), software that helps accountants analyze and report on clients who use QuickBooks Online.

## A few of the figures

| Industry | Net profit margin | Payroll, % of revenue |
| --- | --- | --- |
| [Law firm](https://sumlino.app/law-firm-profit-margin) | 23% | 36.6% |
| [Accounting](https://sumlino.app/accounting-profit-margin) | 19.2% | 41.3% |
| [Dental practice](https://sumlino.app/dental-practice-profit-margin) | 13.9% | 36.6% |
| [Medical practice](https://sumlino.app/medical-practice-profit-margin) | 13.3% | 41.4% |
| [Plumbing and HVAC](https://sumlino.app/plumbing-and-hvac-profit-margin) | 8.2% | 27.1% |
| [Building construction](https://sumlino.app/building-construction-profit-margin) | 4.8% | 9.9% |
| [Full-service restaurant](https://sumlino.app/full-service-restaurant-profit-margin) | 5%* | 34.7% |
| [Trucking](https://sumlino.app/trucking-profit-margin) | 3% | 23.3% |
| [Car dealership](https://sumlino.app/car-dealership-profit-margin) | 2.7% | 7.3% |

\* A wider IRS group that includes this industry. The IRS does not report it alone.

## Files

Net and gross margin side by side: [net profit margin by industry](https://sumlino.app/net-profit-margin-by-industry).

| File | What it holds | Source |
| --- | --- | --- |
| [all-measures.csv](data/all-measures.csv) | Every figure below, one row per industry | IRS and Census |
| [net-profit-margin-by-industry.csv](data/net-profit-margin-by-industry.csv) | Profit before income tax, % of revenue | IRS 2023 |
| [gross-profit-margin-by-industry.csv](data/gross-profit-margin-by-industry.csv) | Revenue left after direct costs. See the [ranking](https://sumlino.app/gross-profit-margin-by-industry) | IRS 2023 |
| [payroll-percentage-of-revenue-by-industry.csv](data/payroll-percentage-of-revenue-by-industry.csv) | Gross wages, % of revenue. See the [ranking](https://sumlino.app/payroll-percentage-of-revenue-by-industry) | Census 2022 |
| [revenue-per-employee-by-industry.csv](data/revenue-per-employee-by-industry.csv) | Revenue for each person on the March payroll. See the [ranking](https://sumlino.app/revenue-per-employee-by-industry) | Census 2022 |
| [rent-percentage-of-revenue-by-industry.csv](data/rent-percentage-of-revenue-by-industry.csv) | Rent, % of revenue. See the [ranking](https://sumlino.app/rent-percentage-of-revenue-by-industry) | IRS 2023 |
| [marketing-percentage-of-revenue-by-industry.csv](data/marketing-percentage-of-revenue-by-industry.csv) | Advertising, % of revenue. See the [ranking](https://sumlino.app/marketing-percentage-of-revenue-by-industry) | IRS 2023 |
| [current-ratio-by-industry.csv](data/current-ratio-by-industry.csv) | Current ratio and quick ratio. See the [ranking](https://sumlino.app/current-ratio-by-industry) | IRS 2023 |
| [days-sales-outstanding-by-industry.csv](data/days-sales-outstanding-by-industry.csv) | Receivables in days of sales. See the [ranking](https://sumlino.app/days-sales-outstanding-by-industry) | IRS 2023 |
| [cash-on-hand-by-industry.csv](data/cash-on-hand-by-industry.csv) | Year-end cash in months of costs. See the [ranking](https://sumlino.app/cash-on-hand-by-industry) | IRS 2023 |

### One file for each industry

[data/by-industry](data/by-industry) holds the full set: 74 files and 21,819 figures, such as [plumbing-hvac.csv](data/by-industry/plumbing-hvac.csv). Each adds pay by role and state, wages by company size, profit of sole owners, debt, price changes, and firm counts. Every row gives the period, who it covers, the source and a link. See them as charts in the [benchmark library](https://sumlino.app/benchmark-library).

## Before you use them

- **IRS figures in the tables above cover S corporations.** Sole proprietors, partnerships and C corporations are not in them. In the files by industry, check the column `Who it covers`.
- **They are totals for an industry, not the middle company.** Large firms count for more.
- **Net margin is before income tax and after officer pay.** How an owner is paid moves it a lot.
- **An empty cell is not zero.** The agency withheld the figure, it failed a quality check, or it does not fit the industry.
- `Wider group than this industry` says Yes where the IRS reports a trade only inside a larger group. Quote those as the group's figure.

## Sources

- [IRS Statistics of Income, Corporation Income Tax Returns Complete Report, tax year 2023](https://www.irs.gov/statistics/soi-tax-stats-corporation-income-tax-returns-complete-report-publication-16)
- [US Census Bureau, 2022 Economic Census, revenue size of firms](https://data.census.gov/table/ECNSIZE2022.EC2200SIZEREVFIRM)

The files by industry also use the Bureau of Labor Statistics, other Census surveys, the Centers for Medicare & Medicaid Services and the SEC. Each row links to its source.

## Reuse

Free to use. The source figures are US government data. Please credit this compilation as:

> Sumlino, US industry benchmarks, from IRS, Census Bureau and Bureau of Labor Statistics figures. https://sumlino.app/industry-benchmarks

Found a mistake? Open an issue. Last updated December 30, 2026.
