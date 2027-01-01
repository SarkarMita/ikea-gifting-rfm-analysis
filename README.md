# Customer Analytics & RFM Segmentation (Gift-ware Retailer)

I analysed two years of online retail transactions (December 2009 to December 2011) to find the most valuable customers and those at risk of churning. I cleaned the data in SQL, segmented customers in Python and built a two-page Power BI report.

> **Disclaimer:** This is my personal portfolio project. "IKEA Gifting" is a fictional business scenario. The project is not affiliated with or endorsed by IKEA, and the data is not IKEA data.

## Key results

- 5,881 customers and $17.4M revenue in the analysis data
- Champions are 22% of customers and bring in 68% of revenue
- 51% of customers are churned (no purchase in the last 90 days of the data)
- The United Kingdom accounts for 83% of revenue

## Dashboard preview

### Page 1
![Dashboard page 1](Project%20Report%20and%20Dashboard%20Image/Page%201.png)

### Page 2
![Dashboard page 2](Project%20Report%20and%20Dashboard%20Image/Page%202%20.png)

### Page 3
![Dashboard page 3](Project%20Report%20and%20Dashboard%20Image/Page%203.png)

### Page 4
![Dashboard page 4](Project%20Report%20and%20Dashboard%20Image/Page%204.png)

| Segment | Customers | Share of customers | Share of revenue | Median days since last order |
|---|---:|---:|---:|---:|
| Champions | 1,291 | 22.0% | 68.1% | 16 |
| Loyal | 1,416 | 24.1% | 15.5% | 65 |
| At Risk | 821 | 14.0% | 9.1% | 374 |
| New | 442 | 7.5% | 2.3% | 26 |
| Lost | 1,524 | 25.9% | 3.8% | 434 |
| Needs Attention | 387 | 6.6% | 1.2% | 93 |

## Suggested actions

| Segment | Action |
|---|---|
| Champions | Protect: early access, account management, monitor for slowing orders |
| Loyal | Grow basket size and order frequency with bundles and volume offers |
| At Risk | Run a win-back campaign, starting with the highest past spenders |
| New | Prompt a second order soon after the first |
| Needs Attention | Send a timely reminder before they cross 90 days |
| Lost | Use low-cost reactivation only |

## Workflow

1. **SQL Server** ([script](sql/01_clean_and_combine.sql)): combine both years, convert date and price types, check data quality, remove exact duplicates. 1,067,371 raw rows become 1,033,036.
2. **Python**: keep rows with a customer ID and positive quantity (779,495 rows), then calculate revenue, RFM scores, segments and the churn flag.
3. **Power BI** ([template](powerbi/ikea_project.pbit)): two report pages, Overview and RFM Analysis.

## Repository structure

```
data/      raw and SQL-cleaned data (zipped CSV)
sql/       cleaning script
python/    RFM segmentation
powerbi/   report template
docs/      business requirements and screenshots
```

## How to run

1. Unzip the two `online_retail_II_page_*` files and import them into SQL Server as `Year 2010-2011` (page 1) and `Year 2009-2010` (page 2). See the note on labels below.
2. Run the SQL script. `RetailCleaned.zip` holds its output (no header row).
3. Download `EcommerceDashboardData.xlsx` from this repository's **Releases** page.
4. Open the `.pbit` in Power BI Desktop. It expects my local file path, so repoint it under **Transform data → Data source settings**.

## Limitations

- The `SourceSheet` labels are swapped in the SQL output and later files: "2009-2010" marks the 2010-2011 rows and vice versa. Dates and results are unaffected.
- Revenue is gross: cancellations and returns are removed, not netted off.
- Non-product lines (such as postage) have not been separately excluded.
- Wholesale and retail customers are not separated.
- Churn uses a fixed 90-day rule, not a predictive model.

## Data source and licence

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The files here have been converted, combined and cleaned from the original.

## About me

I'm Mita Sarkar, a data analyst. This is my project: the business requirements, SQL cleaning, Python segmentation and Power BI report.
