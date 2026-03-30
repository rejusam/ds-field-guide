# NZ Housing Prices — A Full ML Pipeline

---

## Research Question

What drives residential property prices in New Zealand, and how accurately can we predict sale price from observable property characteristics?

This project builds a complete, production-quality machine learning pipeline from raw property data to an evaluated, interpretable model. It is the most technically demanding project in Level 1 — it introduces the sklearn `Pipeline` object, which prevents data leakage by bundling all preprocessing and modelling steps into a single estimator.

---

## Data Source

**Option A — Kaggle**
Search Kaggle for "New Zealand house prices" or "NZ property sales". Several community datasets exist covering Auckland and national property transactions.

**Option B — REINZ via Kaggle**
The Real Estate Institute of New Zealand (REINZ) publishes monthly summary statistics publicly. Some historical transaction-level data is available via community datasets.

**Option C — Melbourne Housing (structural analogue)**
If NZ-specific data is unavailable, the Melbourne Housing Market dataset (Kaggle) has an identical feature structure: suburb, type, price, rooms, bathroom, car, landsize, council area. Substitute NZ for Melbourne throughout.

Expected columns: `suburb` or `region`, `property_type`, `bedrooms`, `bathrooms`, `floor_area_m2`, `land_area_m2`, `age_years` or `year_built`, `sale_price`.

---

## Skills Covered

- sklearn `Pipeline` — why it exists and what problems it solves
- `ColumnTransformer` — applying different transformations to different column types
- Baseline model: Ridge regression with cross-validation
- Regularisation: Lasso (which features get zeroed out?)
- Gradient Boosting Machine (GBM): hyperparameter tuning with `GridSearchCV`
- Model comparison table: CV R², RMSE, and MAE across three estimators
- SHAP values: global feature importance and individual prediction explanation
- Error analysis: where does the model fail, and why?

---

## NZ Context

New Zealand has some of the least affordable housing in the world by income-to-price ratio. Auckland's ratio has exceeded 9:1, placing it among cities like Vancouver and Sydney. Key price drivers in the NZ context:

- **Location within Auckland** (distance to CBD, school zone, harbour proximity)
- **Land area** in a supply-constrained market
- **Property type** (standalone vs unit vs apartment)
- **Council zoning** (affects redevelopment potential)
- **Leaky building era** (~1990–2004): properties from this period carry a price discount due to weathertightness risk

---

## Prerequisites

Level 1 Projects 01–03 completed. Familiarity with sklearn's `fit` / `predict` / `score` interface.
