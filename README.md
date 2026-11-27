# Azure and Intelligent Cloud Profitability Analysis
**Author: Ikechukwu Ralph Okoroafor**
## Interactive Dashboard

[View the live Azure dashboard in Power BI](https://app.powerbi.com/view?r=eyJrIjoiYWQyMWZmMWQtMzZmNS00NDg1LTg5ZTEtYWE1ZjZjY2I2ZDdiIiwidCI6ImY2YjZkZDViLWYwMmYtNDQxYS05OWEwLTE2MmFjNTA2MGJkMiIsImMiOjZ9)

A finance portfolio project using Excel and Power BI to analyze historical profitability and model how revenue growth and costs affect operating income and margins.

## Business Question

How much can cost of revenue increase before forecast operating margin falls below its FY2026 level?

## Scope and Source

Historical figures cover Microsoft's Intelligent Cloud segment, which includes Azure and other businesses.

The analysis uses FY2024–FY2026 reported results. FY2027 forecasts are illustrative scenarios using the FY2026 segment definition.

Source: [Microsoft FY2026 Annual Report, Note 18](https://www.microsoft.com/investor/reports/ar26/index.html)

Monetary figures in the workbooks and dashboards are expressed in USD millions.

## Tools and Methods

- Excel: historical analysis, forecast formulas, scenario selection, and a two-variable sensitivity table.
- Power Query: importing and reshaping Excel tables.
- DAX: scenario-driven revenue, expenses, operating income, margins, and cost headroom.
- Power BI: historical performance and interactive scenario dashboards.

## Forecast Assumptions and Results

| Scenario | Revenue Growth | Cost / Revenue | OpEx Growth | Operating Margin | Cost Headroom |
|---|---:|---:|---:|---:|---:|
| Downside | 15% | 45% | 10% | 39.1% | -2.3 pp |
| Base | 25% | 42% | 7% | 43.7% | 2.4 pp |
| Upside | 35% | 40% | 5% | 47.0% | 5.7 pp |

Cost headroom measures how much the cost-of-revenue ratio could increase while preserving FY2026 operating margin, holding forecast revenue and operating expenses constant.

## Key Findings

- Historical revenue and operating income increased, while gross margin declined from 66.1% in FY2024 to 58.0% in FY2026.
- The Base scenario produces approximately $172.2 billion in revenue and $75.3 billion in operating income.
- Under Base assumptions, a cost-of-revenue ratio of approximately 44.4% preserves FY2026 operating margin, providing 2.4 percentage points of headroom.
- The Downside scenario increases operating income but reduces operating margin below FY2026's level.

## Project Files

- [Excel financial model](Azure_Cloud_Profitability_Analysis.xlsx)
- [Power BI report](Azure_Cloud_Profitability_Analysis.pbix)

## Dashboard Previews

### Scenario Forecast

![Scenario Forecast](scenario-forecast.png)

### Historical Results

![Historical Results](historical-results.png)

## Open and Refresh

Download the Excel workbook and Power BI report.

Open the PBIX file in Power BI Desktop. To refresh the data, update the Excel workbook connection in Data source settings to your downloaded workbook, then select Refresh.

Use the scenario slicer to explore Downside, Base, and Upside assumptions.
