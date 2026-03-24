# HerHealth Analytics: Data-Driven Insights into Women’s Health Challenges

This project analyzes women’s health data, focusing on **PCOS/PCOD** and associated hormonal patterns. The analysis provides insights into factors contributing to these conditions.

## Dataset
- 541 patient records
- Columns:
  - `PCOS` (0 = No, 1 = Yes)
  - `I_beta_HCG` (mIU/mL)
  - `II_beta_HCG` (mIU/mL)
  - `AMH` (ng/mL)
  - `avg_beta_HCG` (average of I and II beta-HCG)
  - `AMH_Risk` (Low, Medium, High)

## Features
- Data cleaning and preprocessing
- Feature engineering: `avg_beta_HCG`, `AMH_Risk`
- Exploratory Data Analysis (EDA) with plots
- Summary statistics and insights

## Plots & Visualizations
- PCOS distribution
- AMH vs PCOS
- Average beta-HCG vs PCOS
- AMH Risk vs PCOS
- Correlation heatmap

## Insights
- PCOS patients tend to have higher AMH levels.
- Average beta-HCG is elevated in some PCOS patients with PCOS.
- High AMH Risk category corresponds to more PCOS cases.
- Data-driven analysis provides clear patterns without machine learning.

## Files
- `pcos_cleaned.csv` – cleaned dataset  
- `HerHealth_Analyiss.ipynb` – Jupyter notebook with all analysis and plots

## Tools Used
- Python 🐍
- Pandas
- Seaborn & Matplotlib
- Jupyter Notebook

**Author:** 
Shubhi Jain
