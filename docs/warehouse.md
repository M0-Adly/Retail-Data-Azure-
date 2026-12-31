# Synapse warehouse notes

[Back to the project](../README.md)

## Recorded batch

The saved [notebook output](../transformation.ipynb) covers **1 January 2020 to 18 May 2024**. These counts come from the Spark run before the warehouse load.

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
| `FactSales` | Transaction total and item count, ideally one row per transaction | Hash on `Transaction_ID` |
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

The [SQL script](../mysql-code.sql) also includes exploratory queries for repeat purchases, time between orders and product pairs.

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
