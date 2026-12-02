# Demand Forecasting — NileCare Pharmacy Group

Machine-learning demand forecasting for the NileCare Pharmacy Group, extending the analytics warehouse and Power BI dashboard in this repository.

- `NileCare_Demand_Forecasting.ipynb` — the full, executed notebook: EDA, leakage-free feature engineering (calendar, lags, rolling means, Ramadan/Eid and post-devaluation flags), time-based train/test split, baselines vs Ridge / Random Forest / HistGradientBoosting / SARIMAX, evaluation (MAE, RMSE, MAPE), and an 8-week ahead forecast. The saved model (Ridge) reaches ~3.7% MAPE on the held-out last 10 weeks.
- `demand_forecast_model.joblib` — the trained model bundle (model + feature order + history + event calendar), saved with joblib.
- `model_metadata.json` — model provenance and test metrics.

To forecast again without retraining: open the notebook and run only the final section, "Load the saved model & predict demand" — it loads the saved .joblib model and produces the next 8 weeks of demand.

Data note: the underlying dataset is a synthetic case study (2023–2024), as documented in the main README.
