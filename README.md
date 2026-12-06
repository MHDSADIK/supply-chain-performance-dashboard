# Supply Chain Performance Dashboard (Power BI)

An interactive Power BI dashboard that shows where a supply chain makes money and where it leaks it, built on the DataCo Smart Supply Chain dataset.

![Supply Chain Performance Dashboard](Images/dashboard-overview.png)

## Business Problem

A supply chain team needs to know:

- Which orders lose money, and how much of the business do they represent?
- Which shipping modes deliver late most often?
- Which regions, products, customers and payment methods drive sales and profit?

This dashboard answers those questions on one page with filters for deeper exploration.

## Dataset

- **Name:** DataCo Smart Supply Chain for Big Data Analysis
- **Source:** (https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- **Licence:** CC0: Public Domain
- **Coverage:** 59.5K orders, 14.4K customers, January 2015 to October 2017
- **Grain:** one row per order item, so orders and customers are counted as distinct values

The data is imported into the `.pbix` file, so you don't need to download the dataset separately to open the dashboard.

## Key Insights

| Insight                | Result |
|------------------------|--------|
| Total sales            | 35M |
| Total profit           | 4M (profit margin 10.76%) |
| Loss-making orders     | 23.4K of 59.5K orders (39.4%) |
| Worst shipping mode    | First Class, late 95.28% of the time |
| Best shipping mode     | Standard Class, late 38.10% of the time |
| Top regions by sales   | Western Europe (about 5.8M) and Central America (about 5.7M) |
| Largest payment method | Debit, 38.31% of sales |

**Takeaway:** the premium shipping mode performs worst on delivery, and almost 4 in 10 orders lose money, which holds the profit margin down.

## Dashboard Features

- **KPI cards:** Total Sales, Profit, Orders, Loss Orders, Loss Order %, Customers, Profit Margin
- **Sales Trend Analysis:** sales over time
- **Sales Share by Payment Method:** donut chart by payment type
- **Late Delivery % by Shipping Mode:** compares delivery performance across modes
- **Top 10 Product Performance:** switchable between Total Sales, Quantity, Profit and Orders
- **Customer Performance Analysis:** customer-level orders, sales and profit
- **Sales and Profit by Region:** regional comparison
- **Filter panel:** Year, Customer Country, Date range, Category, Order Status and Customer ID, with a **Clear Filters** button

## Metric Definitions

| Metric | Definition |
|---|---|
| Total Orders | Distinct count of `Order Id` |
| Loss Orders | Distinct orders with `Order Profit Per Order` below 0 |
| Loss Order % | Loss Orders divided by Total Orders |
| Late Delivery % | Orders with Delivery Status "Late delivery" divided by Total Orders |
| Profit Margin | Total Profit divided by Total Sales |

An order counts as a loss order if any of its item rows has negative profit. All DAX is documented in [docs/DAX_measures.md](docs/DAX_measures.md).

## Tools and Skills

- Power BI Desktop
- DAX (measures, `CALCULATE`, `DIVIDE`, `SWITCH`, `DISTINCTCOUNT`)
- Power Query (data cleaning)
- Data modelling
- Dashboard design: KPI cards, slicers, bookmarks, dynamic metric toggle

## Repository Structure

```
supply-chain-performance-dashboard/
├── README.md
├── .gitignore
├── dashboard/
│   └── Supply-Chain-Dashboard.pbix
├── images/
│   └── dashboard-overview.png
└── docs/
    └── DAX_measures.md
```

## How to Open the Dashboard

1. Download `dashboard/Supply-Chain-Dashboard.pbix` from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free for Windows).
3. Use the filter panel to explore the data, and click **Clear Filters** to reset.

## Possible Next Steps

- Investigate why First Class orders are late so often, for example by region or product category
- Quantify the profit lost on loss-making orders
- Add pages for shipping and delivery analysis and customer segmentation

## Author

**Muhammed Sadik K N**
Data and AI/ML enthusiast | B.E. in Artificial Intelligence and Machine Learning

- LinkedIn: [https://www.linkedin.com/in/sadikczr/]
- GitHub: [https://github.com/MHDSADIK]

Feedback is welcome. Feel free to open an issue or connect on LinkedIn.
