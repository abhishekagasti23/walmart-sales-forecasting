Walmart Sales Forecasting

This project looks at forecasting weekly sales for Walmart stores using a mix of traditional time-series methods and machine learning. The focus wasn’t just on getting lower error numbers, but on building something that reflects how forecasting is actually done in real business settings.

The work starts with a simple, interpretable baseline and gradually moves toward more flexible models, while being careful about validation and avoiding data leakage.

What problem this solves

Retail teams rely on sales forecasts for inventory planning, staffing, promotions, and supply-chain decisions. When forecasts are unreliable, it usually shows up as stock-outs, excess inventory, or missed revenue.

The aim here was to:

Predict weekly sales at the store level

Account for seasonality and longer-term trends

Use external signals like holidays and economic factors

Evaluate models in a way that reflects real future performance

Data used

The dataset contains historical Walmart store-level sales data, including:

Weekly sales

Holiday indicators

Temperature

Fuel price

CPI

Unemployment

The data is time-ordered and spans multiple years, which makes it suitable for both classical time-series models and supervised machine learning.

How the project is structured
Phase 1: Time-series baseline

The first step was to build a SARIMA model. This helped confirm that the data shows clear seasonal patterns and provided a simple, interpretable benchmark.

Key points in this phase:

Time-based train–test split

Focus on understanding trend and seasonality

Used as a reference point rather than a final solution

Phase 2: Machine learning models

After establishing the baseline, the project moves to a machine learning approach.

This phase includes:

Lagged sales features and rolling averages

Calendar features like week and month

Economic variables such as fuel price and unemployment

Store-level clustering and anomaly detection

The main models tested were:

Random Forest

XGBoost

All models were evaluated using time-aware cross-validation so that predictions were always made on future data.

How models were evaluated

A deliberate choice was made to avoid random train–test splits.

Instead:

TimeSeriesSplit was used for validation

Model performance was compared on unseen future folds

The ensemble was evaluated using out-of-fold predictions

This gives a more realistic picture of how the models would behave once deployed.

Results at a high level
Approach	What it showed
SARIMA	Captures seasonality well, but struggles with more complex patterns
ML models	Better accuracy by learning non-linear relationships
Ensemble	Most stable and reliable performance overall

The ensemble approach stood out as the most dependable option.

Extra analysis

Store segmentation
Stores were grouped based on their sales levels and variability. This helps highlight that not all stores behave the same and may benefit from different forecasting strategies.

Anomaly detection
Weeks with unusual sales behavior were flagged. These can point to promotions, disruptions, or events worth investigating further.

Key takeaways

A simple baseline is essential before moving to complex models

Feature engineering makes a big difference for ML models

Validation strategy matters as much as model choice

Combining models often leads to more stable results

Where this can be used

This type of forecasting setup can support:

Inventory and replenishment planning

Promotion and holiday preparation

Store performance monitoring

Early detection of unusual sales patterns

Tools used

Python (Pandas, NumPy)

SARIMA (statsmodels)

Random Forest and XGBoost (scikit-learn)

Time-series cross-validation

Clustering and anomaly detection

Final note

This project was built with realism in mind. The emphasis was on making reasonable modeling choices, validating them properly, and being clear about what the results do — and don’t — say.

