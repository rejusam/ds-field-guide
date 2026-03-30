# Level 1 — The Craft

The four projects in this level build the core skills you will use in every data science task, regardless of domain: reading messy data into memory, auditing it honestly, understanding its structure through visualisation, and fitting a model that can answer a specific question.

The projects are ordered by complexity of the modelling step, not by dataset difficulty. Start at 01 and work through in sequence.

---

## Projects

### 01 · NZ COVID-19 Waves
**Question:** How did case dynamics evolve across New Zealand's COVID-19 response, and what does exponential growth look like in real data?

Data from Our World in Data (OWID), filtered to Aotearoa New Zealand. Covers the full pandemic period from February 2020 through 2023. The dataset includes case counts, hospitalisations, deaths, vaccinations, and testing rates.

Skills: downloading and caching remote data · datetime handling · missing value auditing · rolling statistics · log-linear regression · scientific annotation of time series

---

### 02 · NZ Census: Regional Inequality
**Question:** Can we classify a NZ region's deprivation level from its demographic profile alone?

Data from the Stats NZ 2018 Census (the most detailed publicly available). Explores income, education, housing, employment, and ethnicity at the territorial authority level. Builds toward a classification model using regional indicators.

Skills: merging datasets · groupby aggregation · encoding categorical variables · feature engineering · decision tree and random forest classifiers · cross-validation

---

### 03 · NZ Air Quality
**Question:** Which environmental and meteorological variables best predict next-day PM2.5 concentrations in Auckland?

Data from Auckland Council's air quality monitoring network, combined with NIWA weather station data. Covers multiple monitoring sites across the Auckland region.

Skills: joining datasets by date and location · outlier detection · correlation analysis · feature selection · multivariate linear regression · residual diagnostics

---

### 04 · NZ Housing Prices
**Question:** What drives house prices in New Zealand, and how much does location matter relative to property characteristics?

Data from a Kaggle NZ housing dataset. Includes property type, floor area, land area, number of bedrooms, suburb, and sale price. A full end-to-end ML pipeline from raw data to evaluated model.

Skills: full sklearn pipeline · ColumnTransformer · Ridge, Lasso, GBM · hyperparameter tuning with cross-validation · SHAP values for interpretation

---

## What you should know before starting

- Python basics: loops, functions, list comprehensions
- How to install packages with pip or conda
- How to open and run a Jupyter notebook

No prior machine learning knowledge is assumed. Statistical concepts are introduced as they appear.
