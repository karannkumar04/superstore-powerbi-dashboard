# Superstore Sales Dashboard (Power BI)

A two-page Power BI dashboard of US store orders from 2014 to 2017, shown in Indian rupees.

![Overview page](images/overview.png)

![Where money is lost page](images/where-money-is-lost.png)

## What it shows

- **Sales:** ₹21.18 crore, with a profit of ₹2.64 crore (12.5% margin) from 5,009 orders.
- **Discounts:** order lines discounted by more than 20% lost ₹1.25 crore in total.
- **Furniture:** 32% of sales but only 6% of profit. Tables lose the most.
- **States:** Texas, Ohio and Pennsylvania have the biggest losses.

Both pages have filters for year, region, segment and category.

## Open it

You need [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) on Windows.

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Open `Superstore.pbip`.
3. Go to **Home > Transform data > Edit parameters**. Set `CsvPath` to the full path of `data\superstore_cleaned.csv` on your computer.
4. Click **OK**, then **Apply changes** or **Refresh**.

## Rupee conversion

The original amounts are in US dollars. All of them are converted at one rate, ₹92.19 per $1 (14 December 2026), not the rate on each order's date. To use another rate, change the `RupeesPerDollar` parameter and the text under each page title.

## Files

| Path | What it is |
|---|---|
| `Superstore.pbip` | The file to open |
| `Superstore.Report/` | Pages, charts and theme |
| `Superstore.SemanticModel/` | Data loading, tables and measures |
| `data/superstore_cleaned.csv` | Cleaned data, in US dollars |

## Data source

[Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) on Kaggle, uploaded by Vivek Chowdhury, who credits Tableau's Sample Superstore. The Kaggle page says it is for educational purposes only. Product name spelling and spacing, and date formats, were cleaned. No rows were removed.
