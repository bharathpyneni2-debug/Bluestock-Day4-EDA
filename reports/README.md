Bluestock Day 4 – Exploratory Data Analysis (EDA)

Project Overview

This project performs Exploratory Data Analysis (EDA) on mutual fund datasets to identify trends, patterns, relationships, and insights related to mutual fund performance and investor behavior.

Objectives

- Analyze NAV trends across mutual fund schemes.
- Study Assets Under Management (AUM) growth.
- Analyze monthly SIP inflows.
- Examine category-wise investment inflows.
- Understand investor demographics.
- Analyze state-wise and city-tier investment distribution.
- Study industry folio growth.
- Calculate NAV return correlations.
- Analyze benchmark index performance.
- Visualize portfolio sector allocation.

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

Project Structure

Bluestock_Day4_Project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── EDA_Analysis.ipynb
│
├── reports/
│   ├── charts/
│   ├── EDA_Data_Quality_Report.csv
│   ├── EDA_Statistical_Summary.csv
│   └── 10_Key_EDA_Findings.csv
│
├── src/
├── sql/
└── README.md

Dataset Information

The project uses 10 datasets:

1. Fund Master
2. NAV History
3. AUM by Fund House
4. Monthly SIP Inflows
5. Category Inflows
6. Industry Folio Count
7. Scheme Performance
8. Investor Transactions
9. Portfolio Holdings
10. Benchmark Indices

Data Quality Summary

- Total datasets: 10
- Total NAV records: 46,000
- Total investor transaction records: 32,778
- Total benchmark records: 8,050
- Missing values identified in the SIP dataset: 12
- Duplicate rows: 0 across all datasets

Analysis and Visualizations

- NAV trend analysis
- AUM growth analysis
- SIP inflow trend analysis
- Category inflow heatmap
- Investor age and gender distribution
- Geographic investment analysis
- Folio count growth
- NAV return correlation heatmap
- Benchmark performance analysis
- Portfolio sector allocation

Deliverables

- EDA Jupyter Notebook
- Data quality report
- Statistical summary
- 36 generated PNG charts (subject to final file verification)
- Key EDA findings report

Conclusion

The project explores mutual fund performance, investment patterns, investor demographics, and benchmark trends using Python-based data analysis and visualization.