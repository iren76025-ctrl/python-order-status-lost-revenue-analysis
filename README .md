# Order Status & Lost Revenue Analysis

## Project Overview

This project analyzes e-commerce order status distributions, monthly operational dynamics, and financial losses caused by cancelled and returned orders over a 2024–2025 period using Python. The workflow covers data loading, status categorization, monthly trend tracking, lost revenue quantification, and building a multi-chart HTML dashboard.

## Tools

* **Python**
* **Pandas** (data cleaning, status mapping, grouping, aggregation)
* **Matplotlib / Seaborn** (donut charts, multi-line trend charts, stacked bar charts, dual-axis visualizations)
* **Google Colab / Jupyter Notebook**
* **GitHub** for project publication and GitHub Pages hosting

Open in Google Colab https://colab.research.google.com/drive/1wdH-4JB5DLz1YobqkKhvDebm5L18dBr7

## Dataset

The project uses a transactional order dataset containing order timestamps, statuses, and monetary values:

| File | Description |
| :--- | :--- |
| `orders1.csv | Order records: `order_id`, `user_id`, `order_date`, `order_status` (`completed`, `cancelled`, `returned`, `shipped`, `processing`), `total_amount` |


Open HTML report   https://iren76025-ctrl.github.io/python-order-status-lost-revenue-analysis/

## Repository Structure

```text
order-status-lost-revenue-analysis/
├── README.md
├── data/
│   └── orders1.csv
├── docs/
│   └── index.html
└── notebooks/
    └── Order_Status_&_Lost_Revenue_Analysis.ipynb
```

## Analysis Steps

1. Uploaded and loaded the raw order dataset into Google Colab using `pandas`.
2. Converted `order_date` to datetime format and engineered the `order_month` feature (`YYYY-MM`).
3. Grouped raw order statuses into four business categories: **Completed** (`Успішні`), **Cancelled** (`Скасовані`), **Returned** (`Повернені`), and **In Progress** (`В процесі` — combining `shipped` and `processing`).
4. Analyzed overall order distribution and visualized status shares via a donut chart.
5. Tracked monthly percentage dynamics across each order status group (2024–2025).
6. Quantified monthly lost revenue from cancelled and returned orders using stacked bar charts.
7. Built a combined dual-axis chart comparing monthly Cancel & Return rates (%) and total failure share.
8. Consolidated all four charts into a single standalone HTML dashboard (`base64` encoded) and formulated business conclusions.

## Key Python Topics Used

* Data Loading & Date Processing: `pd.read_csv()`, `pd.to_datetime()`, `.dt.to_period('M')`
* Categorization & Filtering: `.map()`, `.isin()`, `.value_counts()`, `.reindex()`
* Aggregations & Cross-Tabulation: `.groupby()`, `.unstack(fill_value=0)`, `.div(..., axis=0)`
* Data Visualization: `matplotlib.pyplot` (donut charts, line plots with min/max annotations, stacked bar charts with bar labels, dual-axis `twinx()` plots)
* Dashboard Generation: encoding `matplotlib` figures to `base64` via `io.BytesIO` to export an interactive/standalone HTML report

## Key Insights

Based on the analyzed order data (2024–2025):

* **Overall Status Breakdown:** Only **20%** of total orders reach successful completion (`completed`). Another **40%** remain in processing or transit (`processing` / `shipped`), while **40%** (**20% cancelled** and **20% returned**) represent direct business losses.
* **Persistent Operational Bottlenecks:** Monthly status shares remain flat across the entire 2024–2025 period with no structural improvement — *In Progress* orders consistently hold **37–44%**, while *Completed*, *Cancelled*, and *Returned* fluctuate within a **16–24%** band each month.
* **Significant Monthly Lost Revenue:** Cancellations and returns cost the business an average of **$170K–$240K per month** (peaking in February 2024, July 2024, November 2024, and September 2025).
* **Returns Drive Higher Financial Losses:** Returned orders account for the majority of lost revenue (**$100K–$140K/month** in most months), exceeding losses from cancellations (**$85K–$115K/month**).
* **High Combined Failure Rate:** Total failed orders (cancellations + returns combined) steadily account for **36–41%** of all monthly orders (~18–21% per category).

## Recommendations / Next Steps

* **Audit Order Fulfillment & Delivery SLAs:** Investigate why **40%** of orders remain stuck in `processing` or `shipped` states and streamline logistics to convert pending orders into completed sales.
* **Reduce Product Returns ($100K–$140K/mo loss):** Analyze return reasons by product category, improve product descriptions/sizing guides, and strengthen pre-shipment quality checks.
* **Prevent Pre-Shipment Cancellations ($85K–$115K/mo loss):** Speed up order confirmation and dispatch times, and introduce automated reminders or incentives to lower cancellation rates.
* **Segment Losses by Product & Customer Cohort:** Break down lost revenue by SKU, payment method, and customer segment to prioritize the highest-impact fixes.

## Files

* `notebooks/Order_Status_&_Lost_Revenue_Analysis.ipynb` — complete Google Colab notebook with data processing, visualizations, and conclusions
* `docs/index.html` — consolidated HTML dashboard displaying all 4 key charts
* `data/orders1.csv` — transactional orders dataset
