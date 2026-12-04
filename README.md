# Amazon India Sales Dashboard
Student: Raniya Kamaru | Tool used: Microsoft Excel

## 1. Project Overview
This project is an interactive Sales Dashboard created using Microsoft Excel to analyze sales performance and identify business trends.The dashboard will provide a comprehensive, at-a-glance view of Sales, Profit, Products, Orders, Customer Order Status, Payments, Fulfilment, and Geographic Performance, all consolidated in one place.

## 2. Dataset
- source file:Amazon Sales Data India Raniya kamaru.xlsx
- data worksheet: Sheet 1 
- number of rows : 15
- number of columns : 10000
- the transaction data contains these fields:
   - Order_ID          Order identifier
   - Order_Date        Date of the order
   - Category          Product category
   - Product           Product name
   - Quantity          Units in the transaction
   - Unit_Price_INR    Unit price in INR
   - Discount_Pct      Discount percentage recorded for the order
   - Total_Sales_INR   Sales value in INR
   - Profit_INR        Profit value in INR
   - Payment_Method    Payment method used
   - Fulfillment       Fulfillment channel
   - Order_Status      Order status
   - Ship_State        Destination state
   - ORDER COUNT       Order-count measure (1 per row in the supplied data)
   - MONTH             Month bucket used for monthly analysis
-The workbook also includes supporting analysis/pivot-style worksheets
(OBJ 1 through OBJ 4.5, Sheet19) and a DASHBOARD worksheet.

## 3. Data preparation
The dashboard is based on the supplied Sheet 1 table. The following
preparation and interpretation steps are relevant when refreshing or
extending the analysis:
1. Use Sheet1 as the transaction-level source.
2. Preserve the supplied column names or update all dependent pivot tables, charts, and formulas if names change.
3. created a order count column for avoiding double counting and a month-year column
4. Interpret Order_Date as a date and MONTH as the month-level grouping field for the trend analysis.
5. Treat Total_Sales_INR, Profit_INR, Quantity, and ORDER COUNT as numeric measures.
6. Retain category, product, payment, fulfillment, order-status, and state labels as categorical dimensions.
7. Check for blank values, duplicate order identifiers, unexpected category/status labels, and invalid numeric values before refreshing the dashboard.
8. Refresh the workbook's pivot tables/charts after replacing or appending source records, and confirm that the slicer and KPI formulas include the updated data.
9. For identifying cancelled and returned orders, I created a pie chart and bar graph to  simply the data.

## 4. KPI Definitions
these are found using a pivot table: 
- Total Sales :          Sum of Total_Sales_INR   :       ₹155,789,893.89
- Total Profit   :       Sum of Profit_INR         :      ₹33,167,008.49
- Total Orders    :      Sum of ORDER COUNT         :     10,000
- Total Units Sold  :    Sum of Quantity             :    24,926
- Average Order Value  : Total Sales ÷ Total Orders   :   ₹15,578.99
- Total profit  :        total profit/total sales *100 :  21%
                 
## 5. Dashboard Preview
<img width="811" height="632" alt="AMAZON SALES DASHBOARD" src="https://github.com/user-attachments/assets/4aa9b995-60ee-47d3-bfcc-9201f688bb9f" />

## 6. Key Findings
- Electronics & Mobiles is the largest category. It contributes approximately ₹123.57 million, or 79.3% of total sales. Home & Kitchen contributes about 11.5%, and Apparel & Fashion about 6.3%. The top three states by sales are Maharashtra, Karnataka, and Delhi. Their sales contributions are approximately 19.0%, 15.7%, and 14.4%, respectively.
- Laptop Backpack is the highest-sales product in the source data, with approximately ₹26.53 million in sales. Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds, and Smartwatch are the next four products by sales.
- UPI is the most-used payment method, accounting for 4,972 orders (about 49.7%) and approximately ₹78.52 million in sales.
- Amazon (FBA) is the largest fulfillment channel, representing 7,054 orders (about 70.5%) and approximately ₹107.53 million in sales. Delivered orders account for 8,147 of 10,000 records (81.47%).
- Shipped accounts for 868 (8.68%), Cancelled 500 (5.00%), and Returned 485 (4.85%). Returned and cancelled records together represent 985 orders (9.85%). In the supplied data, their recorded profit is zero; this is a dataset characteristic and should not automatically be interpreted as a complete accounting treatment.
- July 2026 is the highest-sales month in the supplied monthly grouping, at approximately ₹6.44 million.

## Recommendations
- Reduce category concentration risk: Electronics & Mobiles dominates sales. Continue monitoring this category while testing ways to grow Home & Kitchen, Apparel & Fashion, and other smaller categories.
- Prioritize high-performing products: Review stock availability, pricing, and promotional plans for Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds, and Smartwatch.
- Investigate returns and cancellations: Review reasons by product, category, state, and fulfillment method. The combined 9.85%  share is a useful starting point for operational investigation.
- Maintain strong regional coverage: Maharashtra, Karnataka, and  Delhi are the largest sales contributors. Compare their order volumes and profitability with other states to identify opportunities for expansion.
- Monitor payment and fulfillment performance: UPI and Amazon (FBA) are the largest channels by order volume. Track service levels and profitability rather than relying on volume alone.
- Review monthly patterns: Use the monthly trend to plan inventory and campaigns, and compare the same months across years before drawing conclusions about seasonality.

## 8. How to Use Dashboard
1. Open Amazon Sales Data India Raniya kamaru.xlsx in Microsoft Excel.
2. Navigate to the DASHBOARD worksheet.
3. Use the Order_Status slicer near the top-right of the dashboard. Select one or more statuses to filter the connected dashboard visuals; use the slicer's clear-filter control to return to the unfiltered view.
4. Review the KPI cards first, then use the charts to investigate monthly, category, product, payment, fulfillment, and state-level  performance.
5. To update the analysis, add or replace records in the source data table on Sheet1, ensure the table/ranges include the new records,and refresh the relevant pivot tables/charts.
6. After refreshing, verify that the KPI cards, chart totals, and slicer all reflect the same filtered dataset.

## 9. Limitations
- The analysis is limited to the fields and records included in the supplied workbook; customer-level, advertising, traffic, inventory, shipping-time, and return-reason details are not present in the documented source table.
- The dataset covers 1 January 2024 through 30 August 2026. It should not be treated as a complete calendar-year 2026 view.
- The dashboard is a descriptive summary. It does not establish why sales, profit, returns, or cancellations changed.
- The source records have one ORDER COUNT per row. If an order can appear in multiple rows in a future dataset, order counting should be reviewed to avoid counting line items as separate orders.
- Profit is recorded as zero for returned and cancelled rows in the  supplied data. The workbook does not provide enough information to validate the accounting policy behind those values.
- The dashboard screenshot displays rounded KPI values (for example, profit margin as 21%). Exact values are shown in the KPI table above.
- Some charts are aggregations and may hide variation within products, states, or time periods.
- Results depend on the quality and completeness of the source data and on refreshing all dependent pivot tables/charts after updates.
