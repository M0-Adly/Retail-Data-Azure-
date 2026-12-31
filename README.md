# Retail Data Warehousing & Analytics on Azure

This project turns retail transaction files into a dimensional warehouse for Power BI. A PySpark notebook in Azure Synapse Analytics prepares three layers in Azure Data Lake Storage Gen2 (ADLS). A dedicated SQL pool loads the Gold tables and exposes six reporting views.

The central modeling problem is that **one transaction can contain several products, but the source gives one total for the whole basket**. The warehouse keeps the sale and its product list in separate tables so analysts can measure revenue and study which products customers buy together.

[Project post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7484593151396139009/) · [PySpark notebook](transformation.ipynb) · [Synapse T-SQL](mysql-code.sql) · [Reporting views](#reporting-views) · [Run guide](#run-guide)

## Architecture

[![Azure retail pipeline from ADLS through Synapse Spark and dedicated SQL pool to Power BI](docs/images/architecture.png)](docs/images/architecture.png)

Follow the top row from left to right, then the bottom row from right to left. Within Spark, each stage builds on the previous DataFrame. The notebook writes all three layers as CSV without rereading the intermediate files. Only Gold feeds the SQL staging tables.

| Stage | ADLS path relative to the container | What happens |
| --- | --- | --- |
| Landing | `raw/raw retail/` | Read a list of CSV or Excel files using a common 13-column schema. |
| Bronze | `bronze/transactions/batch_date=<date>/` | Add an ingestion timestamp and source batch date to the parsed rows. |
| Silver | `silver/transactions/` | Trim text, normalize categories, parse dates and numeric fields, and split the product list. |
| Gold | `gold/<table>/` | Generate dimension keys and export seven related datasets. |

Silver requires a non-null transaction ID and date, positive item count, non-negative cost and a product array with at least one element. It then keeps one row per transaction ID within the batch. Conflicting duplicates have no explicit tie-breaker.

## Power BI report

These static reconstructions show both Power BI pages, including the filters, KPI cards and charts. Select an image to view it at full size. Values retain the rounding and filters shown in each report. The pages use different filters, so their revenue figures are not directly comparable.

### Retail sales performance

[![Sales overview filtered to Los Angeles and Buy One Get One](docs/images/sales-overview.png)](docs/images/sales-overview.png)

With Los Angeles and Buy One Get One selected, warehouse clubs account for about 0.40M of the 867.46K displayed revenue. The page also breaks down sales by month, customer category and product.

### Price change impact

[![Projected results for a two percent price increase across all stores](docs/images/price-impact.png)](docs/images/price-impact.png)

With all slicers set to All, the **+2% price scenario** projects a $1.96M revenue increase. Warehouse clubs contribute $0.89M of that projection. The Power BI model and its measure definitions are outside this repository.

## Recorded batch

The saved [notebook output](transformation.ipynb) covers **1 January 2020 to 18 May 2024**. These counts come from the Spark run before the warehouse load.

| Bronze rows | Silver transactions | Products | Product bridge rows | Sales rows |
| ---: | ---: | ---: | ---: | ---: |
| 1,000,000 | 1,000,000 | 324 | 3,000,343 | 1,005,523 |

> [!IMPORTANT]
> The saved run has **5,523 more sales rows than Silver transactions**. Reconcile these before using revenue totals. One possible cause is the date join. Spark keeps distinct combinations of timestamp and season in `DimDate`, then joins on timestamp alone. Check for timestamps with multiple date keys in Gold and compare row counts after each dimension join. SQL converts the timestamps to calendar dates, so investigate the original timestamps in Spark first.

## Warehouse model

```mermaid
erDiagram
    DimCustomer ||--o{ FactSales : customer
    DimDate ||--o{ FactSales : date
    DimStore ||--o{ FactSales : store
    DimPromotion o|--o{ FactSales : promotion
    FactSales ||--o{ FactProductBridge : contains
    DimProduct ||--o{ FactProductBridge : product
```

These are logical relationships. The notebook identifies customers by name and category, and stores by city and store type. Different people or branches can share those attributes.

| Tables | Row meaning | Dedicated SQL pool distribution |
| --- | --- | --- |
| `DimCustomer`, `DimDate`, `DimStore`, `DimPromotion`, `DimProduct` | One distinct combination of the attributes used for each dimension | Replicated |
| `FactSales` | One row per transaction intended, with item count and total cost | Hash on `Transaction_ID` |
| `FactProductBridge` | One product occurrence in a transaction | Hash on `Transaction_ID` |

All seven warehouse tables use clustered columnstore indexes. The SQL script reads Gold through external tables, filters CSV headers and converts staged strings to warehouse types.

For example, a transaction worth 12.50 containing tea and milk produces one sales row and two bridge rows. Summing the transaction total after joining to both products gives 25.00. Calculate revenue from sales and use the bridge for product frequency or basket analysis. The source provides no per-product revenue allocation.

## Reporting views

| View | Question it helps answer |
| --- | --- |
| `dw.vw_SalesOverview` | Which transactions contributed to sales by date, customer name and store? |
| `dw.vw_CustomerAnalysis` | How much has each customer spent across recorded purchases? |
| `dw.vw_ProductPerformance` | How often does each product appear, and how many distinct customers bought it? |
| `dw.vw_PromotionAnalysis` | How much revenue is associated with each promotion? |
| `dw.vw_StorePerformance` | How do sales compare across cities and store types? |
| `dw.vw_TimeAnalysis` | How does revenue change over time? |

The [SQL script](mysql-code.sql) also includes exploratory queries for repeat purchases, time between orders and product pairs.

### Check sales before reporting

Run this query after loading an isolated batch. Each returned ID contributes more than one row to the sales table. Compare the results with the Gold files to distinguish duplication during transformation from repeated SQL loads.

```sql
SELECT Transaction_ID, COUNT(*) AS SalesRows, COUNT(DISTINCT Date_Key) AS DateKeys
FROM dw.FactSales
GROUP BY Transaction_ID
HAVING COUNT(*) > 1
ORDER BY SalesRows DESC;
```

## Run guide

The repository contains the notebook and warehouse SQL. Supply the source data, Azure resources and Power BI connection separately. Despite its filename, `mysql-code.sql` targets **Synapse dedicated SQL pool**.

1. Prepare a Synapse workspace with a Spark pool, a dedicated SQL pool and ADLS Gen2. Grant the Spark identity read/write access to the relevant paths and the SQL managed identity read access to Gold.
2. In a working copy of the notebook, configure the storage account, container, batch date and source files. The default input is `Retail_Transactions_Dataset.csv`. For Excel, install the matching pandas engine on the driver.
3. The notebook contains repeated transformation blocks. Run the storage configuration cell, then the **last** Spark initialization block through the final CSV writer. Check the row counts and inspect the seven Gold folders before loading SQL.
4. In a private deployment copy of the SQL script, configure the ADLS location and securely supply a new master-key password if a master key is needed. Never reuse the password in the checked-in script. Run the schema, staging, warehouse and load sections in order against an empty target.
5. Reconcile sales counts and totals with Silver, check unmatched dimension keys, then create the six views and connect Power BI to the dedicated SQL pool.

> [!WARNING]
> Spark overwrites each output path. Only Bronze includes the batch date in its path. Dimension keys are regenerated for each batch, and the SQL inserts append rows. Repeating a load can duplicate sales or associate them with the wrong dimension records. Use an isolated target for trial runs.

## License

The project declares the MIT License.
