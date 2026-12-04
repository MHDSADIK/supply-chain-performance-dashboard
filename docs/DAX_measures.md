# DAX Measures

All measures for the **Supply Chain Performance Dashboard** (Power BI). They are built on the `DataCoSupplyChainDataset` table, which has one row per order item, so order and customer counts use `DISTINCTCOUNT`.

## Contents

1. [Base measures](#1-base-measures)
2. [Ratio measures](#2-ratio-measures)
3. [Loss and delivery measures](#3-loss-and-delivery-measures)
4. [Dynamic metric toggle](#4-dynamic-metric-toggle)
5. [Calculated column](#5-calculated-column)
6. [Where each measure is used](#6-where-each-measure-is-used)
7. [Notes on definitions](#7-notes-on-definitions)

---

## 1. Base measures

These aggregate the raw columns. Every other measure builds on them.

### Total Sales
```dax
Total Sales = SUM(DataCoSupplyChainDataset[Sales])
```
Sum of sales value for all rows in the current filter context.

### Total Profit
```dax
Total Profit = SUM(DataCoSupplyChainDataset[Order Profit Per Order])
```
Sum of profit across all rows. Negative values (loss-making rows) reduce the total.

### Total Quantity
```dax
Total Quantity = SUM(DataCoSupplyChainDataset[Order Item Quantity])
```
Total units sold.

### Total Orders
```dax
Total Orders = DISTINCTCOUNT(DataCoSupplyChainDataset[Order Id])
```
Number of unique orders. `DISTINCTCOUNT` is used because the table has multiple rows (items) per order.

### Total Customers
```dax
Total Customers = DISTINCTCOUNT(DataCoSupplyChainDataset[Customer Id])
```
Number of unique customers.

---

## 2. Ratio measures

### Profit Margin
```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```
Profit as a share of sales. `DIVIDE` returns 0 instead of an error when sales are zero.

### Average Order Value
```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```
Average sales value per order.

---

## 3. Loss and delivery measures

### Loss Orders
```dax
Loss Orders =
CALCULATE(
    DISTINCTCOUNT(DataCoSupplyChainDataset[Order Id]),
    DataCoSupplyChainDataset[Order Profit Per Order] < 0
)
```
Number of unique orders that have a negative profit value.

### Loss Order %
```dax
Loss Order % =
DIVIDE(
    [Loss Orders],
    [Total Orders], 0
)
```
Share of orders that are loss-making. This is the KPI highlighted in red on the dashboard.

### Late Delivery %
```dax
late Delivery % =
DIVIDE(
    CALCULATE(
        [Total Orders],
        DataCoSupplyChainDataset[Delivery Status] = "Late delivery"
    ),
    [Total Orders]
)
```
Share of orders with the delivery status "Late delivery". Used with `Shipping Mode` on the axis to compare shipping modes.

---

## 4. Dynamic metric toggle

### Active Metric Value
```dax
Active Metric Value =
SWITCH(
    SELECTEDVALUE('selected slicer'[selected slicer Order], 0),
    0, [Total Orders],
    1, [Total Profit],
    2, [Total Quantity],
    3, [Total Sales],
    BLANK()
)
```
Returns the measure chosen on the toggle above the Top 10 product chart. `'selected slicer'` is a field-parameter table, and its order value picks the measure:

| Order value | Measure shown |
|---|---|
| 0 | Total Orders (default) |
| 1 | Total Profit |
| 2 | Total Quantity |
| 3 | Total Sales |

---

## 5. Calculated column

### Customer Name
```dax
Customer Name =
DataCoSupplyChainDataset[Customer Fname] & " " & DataCoSupplyChainDataset[Customer Lname]
```
Combines first and last name for the Customer Performance table. This is a calculated column, not a measure.

---

## 6. Where each measure is used

| Visual | Measures |
|---|---|
| KPI cards | Total Sales, Total Profit, Total Orders, Loss Orders, Loss Order %, Total Customers, Profit Margin |
| Sales Trend Analysis | Total Sales |
| Sales Share by Payment Method | Total Sales (by `Type`) |
| Late Delivery % by Shipping Mode | late Delivery % (by `Shipping Mode`) |
| Top 10 Product Performance | Active Metric Value (by `Product Name`) |
| Customer Performance Analysis | Total Orders, Total Sales, Total Profit (by `Customer Id` and Customer Name) |
| Sales and Profit by Region | Total Sales, Total Profit (by `Order Region`) |

Average Order Value is available in the model for further analysis.

---

## 7. Notes on definitions

- **Order vs row:** the source data has one row per order item, so orders and customers are counted with `DISTINCTCOUNT`, not `COUNT`.
- **Loss Orders:** an order is counted as a loss order if any of its rows has `Order Profit Per Order` below zero.
- **Late delivery:** based on the `Delivery Status` value "Late delivery" and counted at order level.
- **Zero-safe division:** `DIVIDE` is used for every ratio to avoid divide-by-zero errors.
- **Dependencies:** Loss Order %, Profit Margin, Average Order Value and late Delivery % depend on the base measures, so change those first if a definition needs to change.
