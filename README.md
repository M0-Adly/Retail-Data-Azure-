# Retail sales analysis with Azure Synapse and Power BI

I built this warehouse to answer two questions about retail sales. Which products do people buy together? And how much do they spend on each visit?

The dataset has a million transactions from January 2020 to May 2024. Each row lists everything in the basket, but gives just one price for the entire purchase. That detail shaped the way I designed the tables.

[Project post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7484593151396139009/) · [PySpark notebook](transformation.ipynb) · [SQL queries](mysql-code.sql)

## Power BI dashboards

### Retail sales performance

With the Buy One Get One promotion selected in Los Angeles, warehouse clubs accounted for about $400K of the $867K shown. Monthly sales were lowest in July at $58K.

[![Retail sales in Los Angeles by customer category, store type, month and product](docs/images/sales-overview.jpg)](docs/images/sales-overview.jpg?raw=true)

[View the full sales dashboard](docs/images/sales-overview.jpg?raw=true)

### Price change impact

I used the price slider to explore a 2% increase across all stores. The report projects $1.96M in additional revenue, with $890K coming from warehouse clubs.

[![Power BI price scenario showing current and projected revenue, store impact and projected profit by customer category](docs/images/price-impact.jpg)](docs/images/price-impact.jpg?raw=true)

[View the full price scenario](docs/images/price-impact.jpg?raw=true)

## From a receipt to a sales report

![Retail files flow through ADLS Gen2 and Synapse Spark into a dedicated SQL pool and Power BI](docs/images/architecture.png)

I used PySpark in Synapse to read the transaction files and write three sets of CSVs to Azure Data Lake Storage Gen2. Bronze keeps the incoming fields and batch date. In Silver, I cleaned up names, parsed dates and amounts, and removed duplicate transaction IDs. Gold holds the tables I loaded into the dedicated SQL pool.

Take a receipt for tea and milk that costs $12.50. If I put the full amount against both products, the same sale adds $25 to the report. Instead, I keep the $12.50 in `FactSales` and link the receipt to tea and milk through two rows in `FactProductBridge`. That lets me count how often the pair appears together without assigning a price to either item.

The [Synapse SQL script](mysql-code.sql) includes the table definitions, six reporting views and the query I used to find frequent product pairs.

## A check on the sales totals

The saved Spark run produced 1,005,523 sales rows from 1,000,000 transactions. That leaves 5,523 extra rows to investigate before relying on the revenue figures. The first join I’d check is the date lookup. It builds keys from both timestamp and season, then matches sales on timestamp alone.

[Warehouse schema, reconciliation query and setup notes](docs/warehouse.md)
