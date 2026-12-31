# Retail sales analysis with Azure Synapse and Power BI

I built this warehouse to answer two questions about retail sales. Which products do people buy together? And how much do they spend on each visit?

The dataset has a million transactions from January 2020 to May 2024. Each row lists everything in the basket, but gives just one price for the entire purchase. That detail shaped the way I designed the tables.

[Project post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7484593151396139009/) · [PySpark notebook](transformation.ipynb) · [SQL queries](mysql-code.sql)

## From a receipt to a sales report

![Retail files flow through ADLS Gen2 and Synapse Spark into a dedicated SQL pool and Power BI](docs/images/architecture.png)

I used PySpark in Synapse to read the transaction files and write three sets of CSVs to Azure Data Lake Storage Gen2. Bronze keeps the incoming fields and batch date. In Silver, I cleaned up names, parsed dates and amounts, and removed duplicate transaction IDs. Gold holds the tables I loaded into the dedicated SQL pool.

Take a receipt for tea and milk that costs $12.50. If I put the full amount against both products, the same sale adds $25 to the report. Instead, I keep the $12.50 in `FactSales` and link the receipt to tea and milk through two rows in `FactProductBridge`. That lets me count how often the pair appears together without assigning a price to either item.

The [Synapse SQL script](mysql-code.sql) includes the table definitions, six reporting views and the query I used to find frequent product pairs.

## Power BI

**Sales overview** — With Los Angeles and the buy-one-get-one promotion selected, warehouse clubs account for about $400K of the $867K shown. July was the lowest month in that view at $58K.

**Price change** — I used a what-if slider to see how a price change would affect revenue. With all stores included, a 2% increase gives a projected difference of $1.96M.

<details>
<summary>View both report pages (redrawn previews)</summary>

[![Los Angeles sales by month, customer category, store type and product](docs/images/sales-overview.png)](docs/images/sales-overview.png)

[![Current and projected monthly revenue with a 2% price increase](docs/images/price-impact.png)](docs/images/price-impact.png)

</details>

## A check on the sales totals

The saved Spark run produced 1,005,523 sales rows from 1,000,000 transactions. That leaves 5,523 extra rows to investigate before relying on the revenue figures. The first join I’d check is the date lookup. It builds keys from both timestamp and season, then matches sales on timestamp alone.

[Warehouse schema, reconciliation query and setup notes](docs/warehouse.md)
