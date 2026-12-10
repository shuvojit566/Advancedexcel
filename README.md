# E-Commerce Order & Customer Analytics Platform

An Excel project for exploring order performance, customer activity, product sales, and delivery outcomes using synthetic FY2025 data.



The workbook contains 650 sample orders and three worksheets:

| Worksheet | Purpose |
|---|---|
| Dashboard | KPI cards and charts for the overall order and customer picture. |
| Pivot Analysis | PivotTables and interactive slicers for deeper analysis. |
| Order Data | The source order table used by the analysis. |

## Interactive analysis

Use the slicers for **Region**, **Product Category**, and **Payment Method**. Each slicer is connected to the workbook’s seven PivotTables. Dashboard KPIs and charts use those filtered PivotTables, so selecting a slicer value updates the analysis views. The Order Data sheet remains the source table.

## KPIs

- Net sales
- Gross profit
- Order count
- Average order value
- Profit margin
- On-time delivery rate
- Return rate
- Unique customers

The sample data is synthetic. Costs, customer segments, ratings, statuses, delivery times, and repeat-customer flags are illustrative and should not be treated as actual business results.

## Refreshing the analysis

In Excel, use **Data → Refresh All** to refresh the PivotTables. If you extend the source data beyond the current 650 orders, confirm that the PivotTable source range includes the added rows.



