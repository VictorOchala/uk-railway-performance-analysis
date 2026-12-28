# Rail Intelligence | UK Railway Performance Analysis

**Excel · Power Query · Power BI · DAX**  
**Analysis period:** January to April 2024 | **31,653 ticket transactions** | **65 directional routes**

## Project overview

This project explores simulated UK railway ticket transactions to identify sales trends, popular routes, peak travel demand, service disruption and passenger purchasing behaviour. The objective is to provide a clear overview that could support commercial and operational decision-making.

## Dashboard

![Rail Intelligence Power BI dashboard showing ticket sales, service performance, travel demand, popular routes and disruption causes](images/Rail_Intelligence_Dashboard.png)

[Download the Power BI report](power_bi/UK_Railway_Performance_Analysis.pbix) | [Download the Excel workbook](excel/UK_Railway_Performance_Analysis.xlsx)

## Key performance indicators

| Metric | Result |
|---|---:|
| Gross ticket sales | £741,921 |
| Ticket transactions | 31,653 |
| Average ticket price | £23.44 |
| On-time rate | 86.82% |
| Delay rate | 7.24% |
| Cancellation rate | 5.94% |
| Average delay (delayed journeys only) | 42.21 minutes |
| Refund request rate | 3.53% |
| Online purchase rate | 58.51% |
| Railcard usage rate | 33.91% |

## Key findings and recommendations

| Finding | Recommended action |
|---|---|
| January recorded the highest gross ticket sales (£199,618), while February recorded the lowest (£159,374). | Investigate the route and ticket mix behind the monthly variation before adjusting commercial targets. |
| Manchester Piccadilly to Liverpool Lime Street was the most popular directional route, with 4,628 ticket transactions (14.62% of all transactions). | Prioritise this route for demand and capacity reviews. |
| Demand showed morning and evening peaks; the 18:00 departure hour alone accounted for 3,113 ticket transactions. | Review peak-period capacity and staffing against ticket demand. |
| Weather was the largest recorded disruption cause, accounting for 1,372 of 4,172 disrupted ticket transactions (32.89%). | Review weather resilience and disruption contingency plans alongside signal and staffing issues. |
| Refund requests covered 1,118 transactions with a combined original ticket value of £38,702. | Investigate refund drivers and monitor the potential financial exposure. |

## Analytical approach

- **Power Query:** Standardised inconsistent disruption categories, cleaned text, assigned data types and derived nine analytical fields, including routes, departure hour, advance booking days and journey durations.
- **Excel:** Built a refreshable cleaned data table with 27 columns and a formula-driven KPI summary.
- **Power BI and DAX:** Created a journey calendar, a one-to-many date relationship and 22 measures covering sales, performance, refunds and travel demand.
- **Visualisation and validation:** Designed an interactive report with nine KPI cards, five analytical charts and a journey month slicer. Tested cross-filtering, reconciled headline figures against Excel and checked refresh behaviour after relocating the files.

## Project files

| File | Purpose |
|---|---|
| [Raw dataset](data/railway.csv) | Original ticket transaction records |
| [Data dictionary](data/railway_data_dictionary.csv) | Source field definitions |
| [Excel workbook](excel/UK_Railway_Performance_Analysis.xlsx) | Power Query transformations, cleaned data and KPI calculations |
| [Power BI report](power_bi/UK_Railway_Performance_Analysis.pbix) | Interactive dashboard, data model and DAX measures |
| [Dashboard preview](images/Rail_Intelligence_Dashboard.png) | Full report image |

## Viewing the project

The Power BI report contains imported data and can be opened and explored in Power BI Desktop without a refresh. To refresh, download the complete repository, retain its folder structure and update `Railway_Excel_Path` through **Home > Transform data > Edit parameters** to the local Excel workbook path.

The Excel workbook uses a dynamic CSV path. Open the saved workbook locally in desktop Excel, recalculate if needed (F9), and refresh the queries if you trust the data source.

## Data source and scope

[Maven Analytics: UK Train Rides](https://mavenanalytics.io/data-playground/uk-train-rides), credited to Carlos Pacheco via Tableau Public. The dataset is listed as Public Domain.

This is a portfolio analysis of simulated data, not an official National Rail performance report. Results are measured at ticket transaction level, not unique train service level. Gross sales are before refunds; requested refund ticket value does not represent confirmed refunds paid. Recommendations are illustrative and should be validated against real operational data before implementation.
