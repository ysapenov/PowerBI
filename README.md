# Power BI portfolio

![Power BI](https://img.shields.io/badge/Power_BI-5%2B_years-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-measures-2C5F9E)
![Power Query](https://img.shields.io/badge/Power_Query-M-217346)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-Analytics-0078D7?logo=azuredevops&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-apps-117865?logo=microsoftfabric&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-source-29B5E8?logo=snowflake&logoColor=white)

This portfolio covers five years of Power BI work across finance, engineering management, metals and mining, and retail. It includes report exports, a reusable template, and the DAX and Power Query code behind them.

## Featured reports

### Top 10 Products: Microsoft Fabric app
**Retail.** An interactive product carousel built in Microsoft Fabric. It ranks the top 10 products by sales for any date range, division and channel, with a detail panel for the selected product. Product data and images are blurred.

<img src="assets/previews/fabric-top-10-products.png" alt="Top 10 Products Fabric app with blurred product data"/>

### Fabric capacity monitoring
**Platform administration · F128 capacity.** I use Microsoft's Fabric Capacity Metrics app to control how much capacity each workload uses. It shows which workspaces and semantic models consume the most compute units (CU), where interactive spikes go over 100% and risk throttling, and which items to optimize or reschedule first. The capacity name is blurred.

<img src="assets/previews/fabric-capacity-metrics.png" alt="Fabric Capacity Metrics: CU by item type, utilization over time, and top items by CU"/>

<table>
<tr>
<td width="50%" valign="top">

### [Data Analytics Reporting Tool](projects/Data%20Analytics%20Reporting%20Tool/)
**Finance · 10+ teams.** Data governance, data-quality monitoring, audit and Power BI usage reporting, built on Azure DevOps (OData and REST API) and Microsoft Purview.

<a href="projects/Data%20Analytics%20Reporting%20Tool/Data%20Quality.pdf"><img src="assets/previews/data-analytics-reporting-tool-data-quality.png" alt="Data Quality and Controls monitor"/></a>
</td>
<td width="50%" valign="top">

### [Data-Driven Delivery](projects/Data%20Driven%20Delivery/)
**Engineering management · 20+ teams.** Delivery status, bug heatmaps, flow, QE and anomaly reports across the Epic → Capability → Feature → Story hierarchy.

<a href="projects/Data%20Driven%20Delivery/Delivery.pdf"><img src="assets/previews/data-driven-delivery-delivery.png" alt="Delivery status report"/></a>
</td>
</tr>
<tr>
<td valign="top">

### [Snowflake Performance template](templates/snowflake%20performance/)
**Reusable `.pbit`.** Tracks warehouse queueing and spilled data from `account_usage` system tables. You connect it with three parameters: server, warehouse and look-back window.

<a href="templates/snowflake%20performance/"><img src="assets/previews/snowflake-performance.png" alt="Snowflake performance template"/></a>
</td>
<td valign="top">

### [Plant Operations](projects/Metal%20and%20Mining/)
**Metals and mining · 3 business units.** Technical KPIs for plant engineers, reliability teams and management.

<a href="projects/Metal%20and%20Mining/SKZ.pdf"><img src="assets/previews/metal-and-mining-skz.png" alt="Plant operations dashboard"/></a>
</td>
</tr>
<tr>
<td valign="top">

### [Superstore Sales storytelling](projects/Sales%20Report/)
**Data storytelling challenge.** A 4-page report with a map, drill-downs and DAX, plus a 15-minute insight presentation (Kaggle Superstore data). Includes the `.pbix`.

<a href="projects/Sales%20Report/Task%20Presentation.pdf"><img src="assets/previews/sales-report.png" alt="Superstore sales story"/></a>
</td>
<td valign="top">

### [Heart Visual](projects/Heart%20Visual/)
**DAX puzzle (test task).** It draws a symbol grid with one measure and recolors it from a disconnected slicer table, including a mixed even/odd mode. Includes the `.pbix`.

<a href="projects/Heart%20Visual/"><img src="assets/previews/heart-visual.png" alt="Heart visual built with DAX"/></a>
</td>
</tr>
</table>

Also included: [Azure Data Pipeline](projects/Azure%20Data%20Pipeline/), an end-to-end pet project that loads files with Power Automate into Azure Data Factory and Azure SQL DB, reports on them in Power BI, and tracks the work in Azure DevOps.

## Reusable code

| File | What it does |
|---|---|
| [`measures/var table.dax`](measures/var%20table.dax) | Dynamic "cover category" per product line, using a `VAR` virtual table that combines sales and stock and responds to slicers |
| [`power query/Azure DevOps Commits.pq`](power%20query/Azure%20DevOps%20Commits.pq) | Pulls commits for all repos through the Azure DevOps REST API |
| [`power query/Azure DevOps Pull Requests.pq`](power%20query/Azure%20DevOps%20Pull%20Requests.pq) | Pulls pull requests and reviewers through the REST API |
| [`power query/OData filtered.pq`](power%20query/OData%20filtered.pq) | Server-side filtered OData query against Azure DevOps Analytics |
| [`power query/date filter by paramter.pq`](power%20query/date%20filter%20by%20paramter.pq) | Parameter-driven look-back filter on Snowflake `account_usage` data (feeds the performance template) |
| [`power query/rename columns from master table.pq`](power%20query/rename%20columns%20from%20master%20table.pq) | Renames Snowflake columns to business names from a mapping table instead of hard-coded steps |
| [`power query/refresh date.pq`](power%20query/refresh%20date.pq) | "Last refreshed" timestamp table for report footers |

## Skills shown

Data modeling (star schema, disconnected tables) · advanced DAX (virtual tables, context transition) · Power Query M and REST/OData APIs · Azure DevOps Analytics · Snowflake as a source · report UX (navigation, drill-through, tooltips) · governance and usage monitoring

## Related

- [dbt](https://github.com/ysapenov/dbt): modeling the warehouse layer that feeds reports like these
- [SQL](https://github.com/ysapenov/SQL): the analytical query patterns behind the KPIs
