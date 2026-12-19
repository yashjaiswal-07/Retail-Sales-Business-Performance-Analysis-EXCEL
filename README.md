# 🛒 Retail Sales & Business Performance Analysis

An end-to-end **Excel portfolio project** that turns raw retail CSV files into sales, customer and delivery performance insights, using Power Query, PivotTables, slicers and interactive dashboards.

👤 **Prepared by:** Yash Jaiswal  
🛠️ **Tool:** Microsoft Excel 2021 (Power Query, PivotTables, PivotCharts, Slicers)  
📅 **Analysis period:** January 2016 – February 2021  
🏬 **Industry:** Retail (electronics, online and physical stores, multiple countries)

---

## ❓ Business Problem

Retail data was spread across several datasets, so manual reporting was slow. Management had limited visibility into revenue, profitability, seasonality, customer behaviour and delivery efficiency. This project consolidates the data and answers those questions in one reporting workbook.

## 🎯 Objectives

- Clean, validate and consolidate retail datasets using Power Query
- Measure sales, profitability, geographic and category performance
- Analyse customer demographics, repeat purchasing and order value by channel
- Track delivery efficiency and trends
- Build dashboards and give actionable recommendations

## 🗂️ Dataset

| Dataset | Records | Purpose |
|---|---|---|
| Sales | 62,884 | Transaction line items |
| Customers | 15,266 | Customer demographics and locations |
| Products | 2,517 | Categories, pricing and costs |
| Stores | 67 | Store locations and details |
| Exchange Rates | 11,215 | Currency conversion |

## 🔄 Workflow

1. Business requirement understanding (see the BRD)
2. Data import with Power Query (CSV)
3. Data quality assessment and cleaning
4. Transformation and consolidation into one analytical table
5. KPI development
6. Analysis with PivotTables
7. Dashboard development (PivotCharts and slicers)
8. Business insights and recommendations
9. Validation and documentation

## 📏 KPIs

| Area | KPIs |
|---|---|
| 💰 Sales | Revenue, Cost, Gross Profit, Profit Margin, Orders, Quantity, AOV, YoY Growth |
| 👥 Customer | Customers, Revenue per Customer, Repeat Customers, Repeat Rate, Orders per Customer |
| 🚚 Delivery | Delivered Orders, Average Delivery Days, Fast / Standard / Slow Deliveries, % within 7 Days |

Delivery buckets: **Fast** = 1–3 days, **Standard** = 4–7 days, **Slow** = more than 7 days.

## 📊 Dashboards

| Dashboard | Contents |
|---|---|
| 💰 **Sales Performance** | 6 KPI cards, quarterly revenue and profit trend, YoY growth, category revenue and margin, revenue by country, channel performance. Has slicers for Year, Country and Sales Channel. |
| 👥 **Customer Analysis** | 6 KPI cards, top 10 customers, revenue by gender and age group, customers by country, purchase frequency, revenue per customer by country |
| 🚚 **Delivery Performance** | 6 KPI cards, average delivery days by country, yearly delivery trend, delivery status distribution |
| 🧾 **AOV Analysis** | Online vs physical store average order value (order-level) |

> Add dashboard screenshots here, for example `![Sales Dashboard](images/sales_dashboard.png)`

## 🔍 Key Findings

| Metric | Result | Metric | Result |
|---|---|---|---|
| Revenue | $55.76M | Gross Profit | $32.66M |
| Gross Margin | 58.58% | Orders | 26,326 |
| Unique Customers | 11,887 | Repeat Customer Rate | 61.18% |
| Avg Delivery Time | 4.52 days | Delivered Within 7 Days | 91.54% |

- 🏆 **Computers** lead category revenue ($19.30M). The **United States** leads revenue by country.
- 🏬 **Physical stores** generate 79.55% of revenue. Q4 had the highest order volume every year from 2016 to 2019, but the pattern changed in 2020.
- 📉 Revenue fell about **49.11% in 2020** versus 2019.
- 🧾 **Physical store AOV ($2,137.82) is about 4.60% higher than online AOV ($2,043.79).**
- 🔁 **61.18%** of customers made repeat purchases, and 4,615 customers bought only once.
- ⏱️ Average delivery time improved from **7.17 days in 2016 to 4.03 days in 2020** (3.78 in partial-year 2021).

## 💡 Recommendations

- 📦 Prioritise inventory availability for top categories and plan seasonal promotions.
- 🛍️ Strengthen online product bundling and cross-selling.
- 🎁 Introduce loyalty and repeat-purchase offers for one-time customers.
- 🔎 Investigate the 2020 revenue decline instead of assuming its cause.
- 🚨 Investigate the 472 slow deliveries and keep monitoring fulfilment.

## ⚠️ Assumptions & Limitations

- Each sales record is an order line, identified by `Order_ID` + `Line_Item`.
- `Store_ID = 0` represents online sales. Delivery dates exist only for online orders, so missing delivery dates for physical stores are expected.
- Revenue and cost are **estimates** (quantity × unit price/cost in USD). Discount and inventory data are not available.
- Repeat customers are those with more than one distinct order.
- The dataset ends in **February 2021**, so the partial year is excluded from full-year YoY comparisons.
- Customer age is calculated at the order date.
- Analyses built on separate PivotTable caches (Customer, Delivery, AOV) do not respond to the shared Sales Dashboard slicers.
- Out of scope: Power Pivot, DAX, VBA, Python, SQL, predictive analytics and real-time reporting.

## 🔒 Data Privacy

Customer information is used for analysis only. Personal fields (names, birth dates) have been removed from the published workbook.

## 📁 Repository Contents

```
├── Retail_Sales_and_Business_Performance_Analysis.xlsx   # Final workbook with dashboards
├── Retail_Sales_Business_Performance_Analysis_BRD.pdf    # Business Requirements Document
├── images/                                               # Dashboard screenshots
└── README.md
```

## 🚀 How to Use

1. Download the workbook and open it in **Microsoft Excel 2021 or later** (the workbook uses dynamic array functions).
2. Start on the **Project Overview** sheet and use the navigation links to move between dashboards.
3. Use the slicers on the **Sales Dashboard** to filter by year, country and channel.
4. Refresh the data with **Data → Refresh All** (the Power Query connections point to the original CSV files, so update the file paths if you move them).

## 🧰 Skills Demonstrated

`Power Query (ETL)` · `Data Cleaning & Validation` · `PivotTables & PivotCharts` · `Slicers` · `KPI Design` · `Dashboard Development` · `Business Requirements Documentation` · `Business Insights & Recommendations`

## 📬 Contact

**Yash Jaiswal**  
🔗 [https://www.linkedin.com/in/yash-jaiswal-75yash/(#)] · ✉️ [yashjaiswal07yj@gmail.com](#)
