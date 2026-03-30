# Data Science Field Guide

During my postdoc at Massey University, a few of us started a Coders Club — mostly researchers who used data every day but had never formally studied machine learning. We met fortnightly. I led the data science sessions. The material here grew out of that preparation: notes I wrote the night before, notebooks I debugged the morning of, and problems I thought were worth spending an hour on together.

The curriculum ended up much larger than what we covered in the club, but the spirit is the same. Every project uses real data, asks a question that matters, and tries to get to an answer you can actually explain. I've used New Zealand data wherever I could — partly because it's what I know, partly because it's genuinely good teaching material (Stats NZ, NIWA, and the Ministry of Health maintain unusually clean public datasets).

This is not a textbook. It's a working guide — the kind of thing I wish had existed when I was learning.

---

## How the material is organised

Four levels. Sixteen projects. Each project has a notebook and a short README that explains the question, the data, and why the methods here and not something else.

You don't need to follow the levels in order, but each one builds on the vocabulary of the one before it.

| Level | Theme | Central skill |
|-------|-------|---------------|
| **1 — The Craft** | Public health · demographics · environment · housing | Cleaning, EDA, regression, classification |
| **2 — Language and Text** | Politics · science · health · te reo Māori | NLP, topic modelling, sentiment, transformers |
| **3 — Vision and Signal** | Ecology · cardiology · climate · agriculture | CNNs, LSTMs, time series, transfer learning |
| **4 — Systems and Scale** | Pipelines · equity · deployment · monitoring | MLOps, model cards, APIs, drift detection |

---

## Projects

### Level 1 — The Craft

| # | Project | Data | Methods |
|---|---------|------|---------|
| 01 | [NZ COVID-19 Waves](level_1_the_craft/01_nz_covid19_waves/) | Our World in Data | Cleaning · rolling averages · log-linear regression |
| 02 | [NZ Census: Regional Inequality](level_1_the_craft/02_nz_census_inequality/) | Stats NZ 2018 Census | Aggregation · feature engineering · classification |
| 03 | [NZ Air Quality](level_1_the_craft/03_nz_air_quality/) | NIWA / Auckland Council | EDA · correlation · multivariate regression |
| 04 | [NZ Housing Prices](level_1_the_craft/04_nz_housing_prices/) | Kaggle / REINZ | ML pipeline · model selection · SHAP |

### Level 2 — Language and Text

| # | Project | Data | Methods |
|---|---------|------|---------|
| 01 | [NZ Parliamentary Debates](level_2_language_and_text/01_parliamentary_debates/) | NZ Hansard | TF-IDF · LDA topic modelling |
| 02 | [Epidemiology Abstracts](level_2_language_and_text/02_epidemiology_abstracts/) | PubMed / NCBI API | Clustering · keyword extraction · LSA |
| 03 | [Health Sentiment Analysis](level_2_language_and_text/03_health_sentiment/) | HuggingFace | VADER · logistic regression · DistilBERT |
| 04 | [Te Reo Māori: Language Patterns](level_2_language_and_text/04_te_reo_text/) | Te Hiku Media | N-grams · type-token ratio · code-switching |

### Level 3 — Vision and Signal

| # | Project | Data | Methods |
|---|---------|------|---------|
| 01 | [Aotearoa Bird Classification](level_3_vision_and_signal/01_nz_bird_classification/) | iNaturalist | CNN from scratch · ResNet-18 transfer learning · GradCAM |
| 02 | [ECG Anomaly Detection](level_3_vision_and_signal/02_ecg_anomaly/) | PhysioNet MIT-BIH | BiLSTM · patient-level split · clinical threshold |
| 03 | [NZ Climate Forecasting](level_3_vision_and_signal/03_nz_climate_forecast/) | NIWA CliFlo | STL decomposition · SARIMA · LSTM |
| 04 | [Kiwifruit Disease Detection](level_3_vision_and_signal/04_kiwifruit_disease/) | Kaggle Plant Pathology | EfficientNet-B0 · multi-label classification · GradCAM |

### Level 4 — Systems and Scale

| # | Project | Data | Methods |
|---|---------|------|---------|
| 01 | [Reproducible ML Pipelines](level_4_systems_and_scale/01_ml_pipelines/) | Level 1 housing data | sklearn Pipeline · ColumnTransformer · MLflow |
| 02 | [Model Cards and Health Equity](level_4_systems_and_scale/02_model_cards_equity/) | Synthetic NZ patient cohort | NZDep stratification · fairness metrics · model cards |
| 03 | [Serving a Model as an API](level_4_systems_and_scale/03_model_serving/) | Any trained model | FastAPI · Pydantic · Docker |
| 04 | [Monitoring a Deployed Model](level_4_systems_and_scale/04_monitoring_drift/) | Simulated production stream | KS test · PSI · Evidently |

---

## Setup

**Option A — conda (recommended)**
```bash
conda env create -f environment.yml
conda activate ds-field-guide
jupyter lab
```

**Option B — pip**
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Datasets download automatically on first run and cache in each project's `data/` directory (git-ignored). Level 3 projects need more disk space; a GPU helps but is not required.

---

## A note on New Zealand data

I've used NZ data throughout — OWID (filtered for NZL), Stats NZ Census 2018, NIWA CliFlo station records, Auckland Council air quality monitors, NZ Hansard, Te Hiku Media corpora. Not because the methods are NZ-specific, but because working in a country I know means I can tell when the numbers look wrong.

In Level 4, health equity analyses are stratified by ethnicity and NZDep index. This reflects standard practice in Aotearoa, where Te Tiriti o Waitangi obligations shape how health data should be collected, analysed, and reported.

---

**Dr Reju Sam John**
Computational Epidemiologist · AI/ML Researcher · Data Scientist
Auckland, New Zealand
[rejusamjohn.pages.dev](https://rejusamjohn.pages.dev) · [github.com/rejusam](https://github.com/rejusam)
