# Demand Forecasting — NileCare Pharmacy Group

Machine-learning demand forecasting for the NileCare Pharmacy Group, extending the analytics warehouse and Power BI dashboard in this repository.

- `NileCare_Demand_Forecasting.ipynb` — the full, executed notebook: EDA, leakage-free feature engineering (calendar, lags, rolling means, Ramadan/Eid and post-devaluation flags), time-based train/test split, baselines vs Ridge / Random Forest / HistGradientBoosting / SARIMAX, evaluation (MAE, RMSE, MAPE), and an 8-week ahead forecast. The saved model (Ridge) reaches ~3.7% MAPE on the held-out last 10 weeks.
- `demand_forecast_model.joblib` — the trained model bundle (model + feature order + history + event calendar), saved with joblib.
- `model_metadata.json` — model provenance and test metrics.

To forecast again without retraining: open the notebook and run only the final section, "Load the saved model & predict demand" — it loads the saved .joblib model and produces the next 8 weeks of demand.

Data note: the underlying dataset is a synthetic case study (2023–2024), as documented in the main README.

## Category-level forecasts (new)

Section 13B of the notebook adds per-category models: the top 8 categories by volume (72.9% of units) each get their own Ridge model with the same 14 features and the same held-out test window (per-category MAPE 5.9%–12.4%). `category_forecast_models.joblib` bundles all 8 fitted models; the notebook's standalone category predict subsection loads only that file and produces a **4-week (one month)** per-category forecast table plus indicative order quantities (next-2-weeks forecast + 1 week safety stock, before subtracting stock on hand). `category_models_metadata.json` holds the per-category metrics.
