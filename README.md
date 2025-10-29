# Data Science Assignment — Trader Performance vs Market Sentiment

## 👋 Overview

This project investigates how **market sentiment** (Fear vs Greed) affects **trader performance** using two datasets:

* `fear_greed_index.csv` — market sentiment data
* `historical_data.csv` — trader performance data

The notebook performs data cleaning, merging, statistical testing, and predictive modeling to reveal how sentiment influences trading behavior and profitability.

---

## 🎯 Objectives

* Explore the relationship between trader performance and market sentiment.
* Identify patterns that indicate how traders behave during Fear vs Greed periods.
* Use statistical tests to confirm if differences are significant.
* Build a predictive model for next-day trader outcomes.

---

## 🧱 Folder Structure

```
ds_Ashish/
│
├── notebook_1.ipynb            # Main Colab notebook for analysis
├── README.md                   # This file
├── ds_report.pdf               # PDF report with findings and visuals
│
├── csv_files/                  # Processed & derived data
│   ├── fear_greed_processed.csv
│   ├── historical_cleaned.csv
│   ├── daily_aggregates.csv
│   ├── daily_with_sentiment.csv
│   ├── per_account_summary.csv
│   └── per_symbol_summary.csv
│
└── outputs/                    # Generated visualizations and metrics
    ├── pnl_vs_sentiment.png
    ├── box_<metric>.png
    ├── heatmap_weekday_hour.png
    ├── rolling_corr_30.png
    ├── correlations.json
    ├── stat_tests.json
    └── model_metrics.json
```

---

## ⚙️ How to Run in Google Colab

1. Go to [Google Colab](https://colab.research.google.com)
2. Upload `notebook_1.ipynb`
3. Upload both CSV files:

   * `fear_greed_index.csv`
   * `historical_data.csv`
4. Run all cells (`Runtime → Run all`)
5. Outputs will appear in the folders `/csv_files`, `/outputs`, and the report `ds_report.pdf`

---

## 📊 Analyses Performed

| Step                              | Description                                                                                  |
| --------------------------------- | -------------------------------------------------------------------------------------------- |
| **Data Cleaning & Preprocessing** | Normalized dates, handled missing values, standardized sentiment categories.                 |
| **EDA**                           | Visual analysis of PnL trends, sentiment distribution, and daily metrics.                    |
| **Statistical Testing**           | Mann–Whitney U tests comparing Fear vs Greed performance metrics.                            |
| **Correlation Analysis**          | Measured how sentiment correlates with trader outcomes.                                      |
| **Rolling Correlation**           | Analyzed 30-day moving relationships between sentiment and PnL.                              |
| **Predictive Modeling**           | Logistic regression predicting next-day trading success using sentiment and rolling metrics. |
| **Automated Insights**            | Summarized statistically significant findings and correlations.                              |

---

## 📈 Key Deliverables

* **ds_report.pdf:** Detailed summary with visuals and interpretations.
* **Processed CSVs:** Cleaned and enriched data for further analysis.
* **Statistical & Model Outputs:** JSON files with results for transparency.

---

## 🧠 Insights Summary

* Periods of **Greed** generally align with higher average PnL and increased trading volume.
* **Fear** periods often correlate with lower performance but improved consistency.
* Some metrics show statistically significant differences between Fear and Greed, suggesting trader sentiment sensitivity.
* Predictive modeling indicates sentiment alone offers moderate predictive power, enhanced when combined with historical metrics.

---

## 🔍 Next Steps / Recommendations

* Incorporate additional macroeconomic or social sentiment indicators.
* Extend analysis to symbol-level and account-level time-series modeling.
* Experiment with ensemble or deep learning models for predictive insights.
* Explore intraday sentiment or volatility indices for finer analysis.

---

## 🧾 Author & Submission

**Candidate:** Ashish
**Project:** Trader Performance vs Market Sentiment Analysis
**Deliverables:** Complete Colab notebook, CSVs, PDF report, and README.md
