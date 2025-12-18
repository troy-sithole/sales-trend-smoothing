# Sales Trend Smoothing with Rolling Averages

## Project Overview
This project analyzes monthly retail sales data and applies rolling average
techniques to reduce short-term volatility and reveal underlying sales trends.

The focus is on understanding how different rolling window sizes affect
trend interpretation rather than forecasting future values.

---

## Data
The dataset contains retail sales transactions with order dates and sales
amounts. Transaction-level data is aggregated to monthly totals to create
a regular time series suitable for rolling window analysis.

---

## Methodology
1. Load and inspect retail sales data
2. Convert order dates to datetime format and set as index
3. Aggregate sales to month-end totals using resampling
4. Apply rolling averages with different window sizes (3, 6, and 12 months)
5. Compare smoothing effects and select an appropriate window
6. Visualize the final trend using a 6-month rolling average

---

## Key Insight
Short rolling windows respond quickly to changes but retain more noise, while
longer windows produce smoother trends at the cost of delayed responsiveness.
A 6-month rolling average provides a balanced view of sales performance.

---

## Project Structure
```
sales-trend-smoothing/
├── data/
│ └── retail_sales.csv
├── notebooks/
│ └── rolling_sales_trends.ipynb
├── outputs/
│ └── monthly_sales_6m_rolling_avg.png
└── README.md
```

---

## How to Run This Project
1. Clone the repository:
   ```bash

   git clone https://github.com/your-username/sales-trend-smoothing.git

2. Navigate into the directory:
    ```bash

   cd sales-trend-smoothing

3. Install dependencies:
    ```bash

    pip install pandas matplotlib jupyter

4. Open the notebook:
    ```bash

    python -m notebook

If jupyter notebook doesn't work, using python -m notebook ensures the correct Python environment is used.

5. In the browser, open:
    ```code

    notebooks/rolling_sales_trends.ipynb

6. Run all cells from top to bottom.
