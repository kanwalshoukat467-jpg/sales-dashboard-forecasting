# Sales Dashboard & Forecasting

Interactive Power BI dashboard and Python analysis of retail order data:
500 orders / 1,500 line items across 19 Indian states, covering Electronics,
Furniture, and Clothing categories through 2018.

## Problem

A retail business needs a single view of sales performance — which
categories and states are driving revenue, which are actually profitable,
and where sales are trending — to guide inventory and marketing decisions.

## Data

Two related CSVs joined on `Order ID`:

| File | Rows | Contents |
|---|---|---|
| `data/Orders.csv` | 500 | Order ID, date, customer, state, city |
| `data/Details.csv` | 1,500 | Order ID, amount, profit, quantity, category, sub-category, payment mode |

## Dashboard

[`dashboard/First_Report.pbix`](dashboard/First_Report.pbix) — open with Power BI Desktop. Includes:

- **KPI cards**: Total Sales, Total Profit, Total Quantity
- **Monthly trend line chart**: profit over time
- **Category breakdown**: sales/quantity by category (donut chart)
- **Payment mode breakdown**: order share by payment method (donut chart)
- **Sub-category profit**: bar chart ranking sub-categories by profit contribution
- **Top customers**: combo chart of sales by customer
- **Quarter slicer**: filter the whole report by quarter

## Python analysis & forecasting

[`notebooks/01_sales_analysis.ipynb`](notebooks/01_sales_analysis.ipynb) reproduces the dashboard's core metrics in Python and extends them with:

- Monthly sales & profit trend
- Category / sub-category / payment mode / state breakdowns
- A **3-month sales forecast** using Holt's linear trend method (exponential smoothing)

### Key results

| Metric | Value |
|---|---|
| Total Sales | Rs. 437,771 |
| Total Profit | Rs. 36,963 |
| Profit Margin | 8.4% |
| Categories | Electronics, Furniture, Clothing |
| States covered | 19 |

![Monthly Trend](outputs/monthly_trend.png)
![Category Breakdown](outputs/category_breakdown.png)
![Sales Forecast](outputs/sales_forecast.png)

### On the forecast

Only 12 months of data are available (all of 2018), which is too short to
reliably model yearly seasonality — so this uses a simple trend-based method
rather than a seasonal model that would overstate its own confidence. The
3-month forecast should be read as directional, not a firm prediction; it
would need 2+ years of history to properly account for seasonal effects like
festive-season spikes.

## Project structure

```
sales-dashboard-forecasting/
├── README.md
├── requirements.txt
├── data/
│   ├── Orders.csv
│   └── Details.csv
├── notebooks/
│   └── 01_sales_analysis.ipynb
├── outputs/                      # generated charts
└── dashboard/
    └── First_Report.pbix
```

## How to run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute notebooks/01_sales_analysis.ipynb --output 01_sales_analysis.ipynb
```

## What I'd improve next

- Extend to multi-year data once available, and move to a seasonal
  forecasting model (e.g. SARIMA or Prophet) that can capture yearly cycles.
- Add discount/cost columns (if available) to explain why some sub-categories
  sell well but contribute little profit.
- Publish the Power BI report to the Power BI Service for a live, shareable link.

## Dataset

Retail order dataset (India, 2018) — Orders and Order Details, commonly used
for Power BI dashboard practice projects.
