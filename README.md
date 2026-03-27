# Retail Sales Sector Trend Analysis

## Overview

This project analyzes retail sector performance using time-series retail sales index data.
The goal is to identify long-term trends across retail industries and highlight sectors experiencing growth or decline.

The analysis was performed using Python for data processing and exploratory analysis, followed by dashboard visualization in Power BI.

---

## Technologies Used

* Python
* pandas
* Matplotlib
* Jupyter Notebook
* Microsoft Power BI
* GitHub

---

## Dataset

Retail sales index dataset from the UK Office for National Statistics (ONS).

The dataset contains time-series data measuring retail sector performance across multiple industries.

---

## Key Questions

* Which retail sectors show the strongest long-term growth?
* Which sectors are declining?
* How do different retail categories compare over time?

---

## Project Workflow

1. Load and inspect the raw CSV dataset
2. Clean and filter the data using pandas
3. Transform the dataset for time-series analysis
4. Analyze sector trends over time
5. Create visualizations to compare retail sector performance
6. Build an interactive Power BI dashboard

---

## Key Findings

* Technology-related retail sectors show relatively stable or improving trends.
* Physical media sectors such as books and recorded media show long-term decline.
* Non-store retail demonstrates consistent growth, reflecting the expansion of e-commerce.

---

## Example Visualization

![Retail Sector Trends](visuals/sector_trends.png)

---

## Project Structure

```
retail-sales-sector-analysis
│
├── data
│   ├── raw
│   └── processed
│
├── notebooks
│   └── retail_sales_analysis.ipynb
│
├── dashboard
│   └── retail_sales_dashboard.pbix
│
├── visuals
│   └── sector_trends.png
│
└── README.md
```

---

## How to Run the Project

1. Clone the repository
2. Open the notebook in Jupyter Notebook
3. Run all cells to reproduce the analysis
4. Open the Power BI dashboard file to explore the interactive visualizations
