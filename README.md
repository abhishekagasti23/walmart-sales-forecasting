# 🛒 Walmart Sales Forecasting & Advanced ML Analysis

**Retail sales forecasting case study using time-series and machine learning, with realistic validation and business-ready insights.**

---

## 🔎 Overview

This project focuses on forecasting **weekly sales for Walmart stores** using a mix of
classical time-series models and modern machine learning techniques.

The emphasis is not just on lowering error metrics, but on building a forecasting
workflow that reflects how models are **evaluated and trusted in real business settings**.

The work starts with a statistical baseline and progresses to a production-style ML
pipeline, with careful attention to **data leakage, validation strategy, and interpretability**.

---

## 🎯 Business Problem

Retail sales forecasts directly impact:

- Inventory and replenishment planning  
- Staffing and store operations  
- Promotions and holiday readiness  
- Supply-chain coordination  

Unreliable forecasts often lead to **stock-outs, excess inventory, or missed revenue**.

### Objectives
- Forecast weekly sales at the **store level**
- Capture **seasonality and long-term trends**
- Incorporate **external economic and calendar signals**
- Evaluate models in a way that reflects **future performance**

---

## 📊 Dataset

Historical Walmart store-level sales data including:

- Weekly sales per store  
- Holiday indicators  
- Temperature  
- Fuel price  
- Consumer Price Index (CPI)  
- Unemployment rate  

The dataset spans multiple years and is fully **time-ordered**, making it suitable for
both time-series modeling and supervised machine learning.

---

## 🧠 Approach

The project is structured in two phases.

---

### Phase 1 — Statistical Baseline (SARIMA)

A SARIMA model is used to establish a strong, interpretable baseline and to understand
the underlying trend and seasonal structure in the data.

**Key focus areas:**
- Time-based train–test split  
- Seasonal pattern identification  
- Interpretable baseline performance  

This phase serves as a reference point rather than a final solution.

---

### Phase 2 — Machine Learning & Advanced Analytics

The second phase extends the baseline with a full ML pipeline:

- Lagged sales features and rolling averages  
- Calendar features (week, month)  
- External economic indicators  
- Store-level segmentation  
- Anomaly detection  

**Models evaluated:**
- Random Forest Regressor  
- XGBoost Regressor  

All models are evaluated using **time-aware cross-validation** to avoid data leakage.

---

## ✅ Model Evaluation Strategy

To ensure realistic performance estimates:

- Random data splits were avoided  
- `TimeSeriesSplit` was used for validation  
- Ensemble performance was measured using **out-of-fold predictions**  

This approach provides a more reliable estimate of how the models would perform on
unseen future data.

---

## 📈 Results Summary

| Approach | Key Insight |
|--------|-------------|
| SARIMA | Strong baseline, captures seasonality well but limited with complex patterns |
| ML Models | Improved accuracy by learning non-linear relationships and external effects |
| Ensemble | Most stable and reliable performance using out-of-fold evaluation |

The ensemble approach delivered the most consistent and realistic results, making it
the preferred option for deployment.

---

## 🔍 Additional Analysis

### Store Segmentation
Stores were grouped into clusters based on sales level and variability.  
This highlights differences in store behavior and supports tier-specific strategies.

### Anomaly Detection
Unusual sales weeks were flagged to identify potential promotions, disruptions,
or data quality issues, adding a monitoring layer beyond forecasting.

---

## 💡 Key Takeaways

- A simple, interpretable baseline is essential before applying complex models  
- Feature engineering significantly improves ML performance  
- Validation strategy matters as much as model choice  
- Ensembles improve stability and reduce model-specific weaknesses  

---

## 🚀 Impact & Use Cases

This forecasting framework can support:

- Inventory and replenishment planning  
- Promotion and holiday preparation  
- Store-level performance monitoring  
- Early detection of unusual sales behavior  

---

## 🛠 Tools & Techniques

- Python, Pandas, NumPy  
- SARIMA (statsmodels)  
- Random Forest, XGBoost (scikit-learn)  
- Time-series cross-validation  
- Clustering and anomaly detection  

---

## 📌 Final Note

This project was built with **realism over flashiness** in mind.
The focus is on making reasonable modeling choices, validating them correctly,
and clearly communicating what the results do — and do not — represent.
