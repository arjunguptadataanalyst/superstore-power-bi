# Superstore sales and profit dashboard in Power BI

**Arjun Gupta · [Arjun Analyst](https://arjunguptadataanalyst.github.io/) · [Read the Power BI case study](https://arjunguptadataanalyst.github.io/retail-sales-power-bi.html) · [About the dataset](https://arjunguptadataanalyst.github.io/superstore-sales-dataset.html) · [Dataset and .pbix on Kaggle](https://www.kaggle.com/datasets/arjunguptadatanalyst/superstore-sales-power-bi-dashboard-2019-2020) · [Profit analysis in a Python notebook](https://www.kaggle.com/code/arjunguptadatanalyst/superstore-sales-analysis-where-profit-leaks)**

Office Supplies led sales, yet Technology earned **51.6% of total profit** on only 30.1% of sales. I used the Superstore sample to compare the sales mix with the profit mix, then investigated the result by region.

![Technology earned a 19.2% margin, Office Supplies 11.6% and Furniture 2.2%. The two bars show each category’s share of sales and profit.](preview.svg)

## What the report data shows

| Category | Order lines | Sales | Profit | Margin |
| --- | ---: | ---: | ---: | ---: |
| Office Supplies | 3,569 | 643,707.69 | 74,797.25 | 11.6% |
| Technology | 1,083 | 470,587.99 | 90,458.25 | 19.2% |
| Furniture | 1,249 | 451,508.65 | 10,006.61 | 2.2% |
| **Total** | **5,901** | **1,565,804.32** | **175,262.11** | **11.2%** |

The Central region stood out. Furniture lost 1,534.79 there on sales of 105,505.45, while Furniture turned a profit in the other three regions. I would examine subcategories within Central before recommending a change across all regions.

The table and preview use all 2019 and 2020 sample rows. Sales and profit use the source units. Margin is the sum of profit divided by the sum of sales. Values are rounded independently.

## Dashboard screenshot

This screenshot shows the first page of the original Power BI report with region filters and a sales and profit map. The Orders card counts 5,901 lines across 3,003 distinct orders.

![Superstore Power BI dashboard showing 1.57M in sales, 175.3K in profit, regional filters and a map of sales and profit across the United States.](superstore-power-bi-sales-dashboard.png)

## Open the editable report

1. Download and extract [Superstore-PowerBI.zip](Superstore-PowerBI.zip). Keep the project file and its two folders together.
2. Open `Superstore.pbip` in a version of [Power BI Desktop that supports projects](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview). Select **Refresh** to load the packaged sample. The query reads a compressed copy of [superstore.csv](superstore.csv) from the project itself.
3. On **Page 1**, use the Region slicer and select a category. Review the changes in sales, profit, payment mode and shipping mix. **Page 2** contains daily sales and profit charts with forecast settings. The **Tooltip** page shows category sales.
4. Run [check-totals.dax](check-totals.dax) in DAX query view to compare the results with the table above. For the Central example, filter a matrix by Region, place Category on rows and use the Net sales and Total profit measures.

The original **Orders** card counts order lines. The 5,901 lines belong to **3,003 distinct orders**. The public model includes both measures so readers can check the distinction. Average time from order to shipment was 3.93 days per line.

## Two Superstore samples

| Source | Order years | Lines | Distinct orders | Sales | Relevant fields |
| --- | --- | ---: | ---: | ---: | --- |
| Power BI model | 2019–2020 | 5,901 | 3,003 | 1,565,804.32 | Payment Mode and shipping dates |
| [Excel comparison sample](Superstore%20-%20comparison%20sample.xlsx) | 2016–2019 | 9,994 | 5,009 | 2,297,200.86 | Discount and a separate Returns sheet |

The original report imports a CSV. The Excel sample contains different rows and lacks Payment Mode. Use it independently for discount or returns analysis. Count distinct order keys before joining Returns to avoid duplicating sales.

## About the public version

I kept the original report layout, theme and background from the PBIX and rebuilt the import model for sharing. The public project uses replacement order keys, omits customer names and IDs, and excludes the private source path and cloud connections. The separate Excel sample also replaces identifiers and staff names and clears customer names, cities and postal codes.

The chart above was calculated from the exported sample. The model’s embedded data, report field references and totals were checked against the original. The rebuilt project has not yet been tested in Power BI Desktop.
