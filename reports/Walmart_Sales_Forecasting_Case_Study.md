# Walmart Sales Forecasting – Case Study

## Overview
This case study focuses on forecasting weekly sales for Walmart stores using both
classical time-series techniques and machine learning models. The goal was to
build a forecasting approach that is accurate, realistic, and suitable for
business decision-making.

Rather than focusing only on model accuracy, the project emphasizes proper
validation, interpretability, and avoiding common pitfalls such as data leakage.

---

## Business Context
Retail sales forecasts influence inventory planning, staffing decisions,
promotion timing, and supply-chain operations. Poor forecasts can lead to
stock-outs, excess inventory, or missed revenue opportunities.

This project aims to provide a forecasting framework that can be trusted
under real-world conditions.

---

## Data Description
The dataset contains historical, store-level Walmart sales data, including:
- Weekly sales figures
- Holiday indicators
- Economic and environmental variables such as fuel price, CPI, unemployment,
  and temperature

The data spans multiple years and is time-ordered, making it suitable for
time-series analysis and supervised learning.

---

## Modeling Approach

### Phase 1: SARIMA Baseline
A SARIMA model was used as a starting point to capture trend and seasonal
patterns. This provided an interpretable benchmark and confirmed the presence
of strong seasonality in the data.

Key aspects:
- Time-based train–test split
- Seasonal structure identification
- Baseline performance comparison

---

### Phase 2: Machine Learning Models
Building on the baseline, machine learning models were introduced to capture
more complex, non-linear patterns.

This phase included:
- Lagged sales features and rolling averages
- Calendar features (week, month)
- Economic indicators
- Store-level clustering
- Anomaly detection

Models evaluated:
- Random Forest
- XGBoost

All models were evaluated using time-aware cross-validation.

---

## Evaluation Strategy
To ensure realistic performance estimates:
- Random train–test splits were avoided
- TimeSeriesSplit was used for validation
- Ensemble performance was measured using out-of-fold predictions

This approach better reflects how the models would perform on future data.

---

## Results Summary

| Model Type | Observation |
|----------|-------------|
| SARIMA | Strong seasonal baseline but limited with complex relationships |
| ML Models | Improved accuracy using non-linear patterns |
| Ensemble | Most stable and reliable performance overall |

---

## Additional Analysis

### Store Segmentation
Stores were grouped based on sales level and variability, allowing for
store-tier-specific insights and potential forecasting strategies.

### Anomaly Detection
Unusual sales weeks were flagged to highlight potential promotions,
disruptions, or data quality issues.

---

## Key Takeaways
- Establishing a baseline is essential before applying complex models
- Feature engineering significantly improves ML performance
- Validation strategy is critical for trustworthy forecasts
- Ensembles improve stability and robustness

---

## Conclusion
This project demonstrates a practical, end-to-end retail forecasting workflow.
The emphasis on validation discipline and interpretability makes the solution
suitable for real-world analytics and decision support.

