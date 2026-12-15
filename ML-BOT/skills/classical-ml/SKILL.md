---
name: classical-ml
description: >-
  Use when the user asks about classical (non-LLM) machine learning on tabular
  or time-series data: framing, splits and leakage, features, baselines, linear
  and boosting models, sklearn pipelines, CV, metrics, imbalance, tuning, SHAP,
  forecasting, deployment, monitoring and drift.
---
# Classical machine learning

## Freshness and evidence rules
- Written December 2026. Library APIs (scikit-learn, XGBoost, LightGBM, CatBoost, SHAP) change between versions; check the installed versions and current official docs before giving code.
- Published benchmark comparisons between model families depend on datasets; verify claims on the user's data.
- Runtime and memory estimates for training are estimates; measure on the user's hardware.

## What to ask first
1. Business question and decision the model supports. What happens with a wrong prediction (cost of false positive vs false negative)?
2. Task type: regression, binary/multiclass classification, ranking, forecasting, anomaly detection, clustering.
3. Data: rows, columns, types, target definition, time range, missing values, how labels were obtained.
4. Deployment: batch or online, latency, retraining frequency, interpretability or regulatory needs.
5. Current baseline (rules, heuristics, existing model) and metric that matters.

## Problem framing
- Define the prediction unit, target, prediction time (what is known at that moment), and evaluation metric tied to the decision.
- Check that enough labelled examples exist and labels are reliable; label noise caps achievable quality.
- Prefer the simplest model that meets the requirement; complexity must earn its keep.

## Data splits and leakage
- Split train/validation/test first, before any preprocessing. Never fit anything on test data; fit transformers on train and only transform validation/test.
- Leakage = using information not available at prediction time. Symptoms: suspiciously high validation scores that collapse in production.
- Common leaks: preprocessing/feature selection on all data; target-derived features; future data in time-dependent tasks; duplicates or the same entity (user, patient, device) in both train and test; preprocessing fitted before splitting inside CV.
- Grouped data: use GroupKFold / GroupShuffleSplit so one entity is not in both sides.
- Time-ordered data: split by time; use TimeSeriesSplit (train on past, test on later data), optionally with a gap.
- Pipelines (`Pipeline`, `ColumnTransformer`) apply the right fit/transform to each subset and are the recommended guard against leakage in CV and tuning.
- Keep the test set untouched until the end; repeated tuning on it turns it into a validation set.

## Baselines
- Always start with trivial baselines: majority class / mean or median prediction; simple rules; linear or logistic regression.
- A complex model is only useful if it beats the baseline by more than CV noise.

## Feature engineering
- Numeric: scaling (needed for linear models, SVM, kNN, neural nets; not for trees), log transforms for skewed values, clipping outliers.
- Categorical: one-hot for low cardinality; ordinal encoding; target/mean encoding only inside CV folds to avoid leakage; CatBoost and recent boosting versions handle categoricals natively.
- Missing values: impute (median/most frequent) and add missingness indicators; some boosting libraries handle NaNs natively.
- Dates: extract components, cyclical encodings for periodic features, time since event.
- Text: TF-IDF or embeddings.
- Domain features (ratios, aggregates over past windows) often matter more than model choice; compute aggregates only from data available before prediction time.

## Models
- Linear/logistic regression (with Ridge/Lasso/ElasticNet regularization): fast, interpretable, strong baseline; needs scaling and handles linear relations.
- Decision trees: interpretable, overfit easily.
- Random forest / extra trees: robust, little tuning, good baseline for tabular data.
- Gradient boosting: usually the strongest on tabular data.
  - XGBoost: regularized boosting, handles missing values, histogram methods.
  - LightGBM: fast, leaf-wise growth, efficient on large data; can overfit small datasets.
  - CatBoost: strong defaults, native categorical handling, ordered boosting to reduce target leakage.
- kNN, SVM, Naive Bayes: useful in specific cases (small data, text).
- Ensembles/stacking: small gains at the cost of complexity.

## scikit-learn pipelines
```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold, cross_validate

pre = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), num_cols),
    ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")),
                      ("oh", OneHotEncoder(handle_unknown="ignore"))]), cat_cols),
])
model = Pipeline([("pre", pre), ("clf", LogisticRegression(max_iter=1000))])
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_validate(model, X_train, y_train, cv=cv, scoring=["roc_auc", "average_precision"])
```

## Cross-validation
- k-fold (5–10) for i.i.d. data; stratified for classification; grouped for entities; time series split for temporal data.
- Report mean ± std across folds; small differences within std are noise.
- Nested CV when both tuning and unbiased evaluation are needed on limited data.
- Control randomness with fixed seeds for reproducibility.

## Metrics per task
- Classification: accuracy is misleading with imbalance. Use precision, recall, F1, ROC AUC, PR AUC (average precision) for rare positives, log loss for probability quality, confusion matrix. Calibrate probabilities (Platt/isotonic) if decisions use them. Choose the decision threshold by business costs, not 0.5 by default.
- Regression: MAE (robust, interpretable), RMSE (penalizes large errors), R², MAPE/sMAPE for relative error (unstable near zero).
- Ranking: NDCG, MAP, MRR.
- Forecasting: MAE/RMSE/MAPE, and compare with naive baselines (last value, seasonal naive).
- Imbalanced or cost-sensitive tasks: report metrics per class.

## Class imbalance
- First choose metrics that reflect the minority class (PR AUC, recall at fixed precision).
- Class weights (`class_weight="balanced"`, `scale_pos_weight`) are a simple start.
- Resampling (random over/under-sampling, SMOTE) only on training folds, inside the pipeline (imbalanced-learn pipelines), never before splitting.
- Threshold tuning often helps more than resampling.
- Check calibration after rebalancing.

## Hyperparameter tuning
- Grid search for small spaces; randomized search or Bayesian optimization (Optuna) for larger ones.
- Tune on CV of the training set; evaluate once on the test set.
- Boosting: learning rate vs number of trees (use early stopping on a validation set), depth/num_leaves, min child samples, subsampling, column sampling, regularization.
- Beware overfitting to CV with many trials; keep a hold-out or nested CV.

## Interpretability
- Linear models: coefficients (with scaled features).
- Trees: impurity-based feature importance is biased toward high-cardinality features; prefer permutation importance on held-out data.
- SHAP: game-theoretic attribution of each prediction to features; TreeExplainer is efficient for tree models. Global summary plots, local explanations, dependence plots. SHAP shows association within the model, not causation.
- Partial dependence / ICE for feature effects.
- Check explanations for leakage: a dominant unexpected feature often signals a leak.

## Time series basics
- Components: trend, seasonality, cycles, noise. Check stationarity; differences or transforms if needed.
- Baselines: naive, seasonal naive, moving average; classical models: exponential smoothing (ETS), ARIMA/SARIMA, Prophet-style additive models.
- ML approach: gradient boosting on lag features, rolling statistics, calendar features; all computed from past only.
- Validation: rolling/expanding windows (backtesting), never shuffled k-fold.
- Multi-step forecasts: recursive, direct, or multi-output strategies; evaluate at the horizons that matter.
- Watch for regime changes; retrain periodically.

## Deployment, monitoring, drift
- Save the whole pipeline (preprocessing + model) with versioned data and code; reproduce training.
- Validate inputs at serving (schema, ranges, missing columns); log predictions and features.
- Monitor: data drift (feature distribution changes, e.g. PSI, KS tests), prediction drift, and performance once labels arrive (labels are often delayed).
- Concept drift: relation between features and target changes; triggers retraining.
- Training-serving skew: ensure identical preprocessing in both; pipelines help.
- Plan retraining schedule, rollback, and shadow/A-B evaluation of new models.
- Document intended use, metrics, limitations (model card).

## Sources
- scikit-learn cross-validation: https://scikit-learn.org/stable/modules/cross_validation.html
- scikit-learn common pitfalls and leakage: https://scikit-learn.org/stable/common_pitfalls.html
- scikit-learn pipelines: https://scikit-learn.org/stable/modules/compose.html
- scikit-learn metrics: https://scikit-learn.org/stable/modules/model_evaluation.html
- scikit-learn model selection and tuning: https://scikit-learn.org/stable/modules/grid_search.html
- scikit-learn probability calibration: https://scikit-learn.org/stable/modules/calibration.html
- scikit-learn permutation importance: https://scikit-learn.org/stable/modules/permutation_importance.html
- TimeSeriesSplit: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html
- XGBoost: https://xgboost.readthedocs.io/en/stable/
- LightGBM: https://lightgbm.readthedocs.io/en/stable/
- CatBoost: https://catboost.ai/docs/en/
- SHAP: https://shap.readthedocs.io/en/latest/
- imbalanced-learn: https://imbalanced-learn.org/stable/
- Optuna: https://optuna.readthedocs.io/en/stable/
