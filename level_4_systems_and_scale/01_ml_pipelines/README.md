# Project 01 — Building Reproducible ML Pipelines

**Question:** How do we prevent data leakage, ensure reproducibility, and package a model for reuse?

---

## Data

This project reuses the NZ housing dataset from Level 1 Project 04. That dataset contains residential property sale records with features including floor area, land area, number of bedrooms/bathrooms, region, property type, and sale price. The same CSV file is loaded here; no additional download is required if you have already run Level 1 P04.

If you have not run Level 1 P04, the notebook downloads the data automatically from the same source.

---

## Skills developed

| Skill | Description |
|-------|-------------|
| `sklearn.pipeline.Pipeline` | Chain preprocessing and modelling steps into a single estimator |
| `ColumnTransformer` | Apply different transformers to numeric and categorical columns simultaneously |
| `FunctionTransformer` | Wrap a Python function as a sklearn-compatible transformer |
| Cross-validation without leakage | `cross_val_score` on a Pipeline object guarantees no information passes from validation fold to training |
| Pipeline serialisation | Save and reload a fitted Pipeline with `joblib` |
| Config-driven hyperparameters | Load model settings from a YAML file to separate code from configuration |
| MLflow experiment tracking | Log parameters, metrics, and model artifacts across multiple runs |
| Unit testing ML code | Test data shape, output range, and absence of leakage |

---

## Why this matters

A common and consequential failure mode in ML projects is fitting preprocessing steps — particularly scalers and imputers — on the entire dataset before splitting into train and test sets. When the scaler has seen the test set during fitting, the normalised test features carry information about the test distribution into the model's performance estimate. The result is an optimistic evaluation that does not reflect how the model will behave on genuinely unseen data.

sklearn Pipelines prevent this by design: when you call `cross_val_score(pipeline, X, y)`, sklearn fits the entire pipeline (including all preprocessing) only on the training fold of each split. The validation fold is transformed using parameters estimated from training data only. There is no way to accidentally leak.

Beyond correctness, Pipelines make models deployable: a single `joblib.dump(pipeline, 'model.pkl')` captures the fitted scaler, imputer, encoder, and model in one object. Anyone who loads that file gets a predict-ready estimator without needing to reconstruct the preprocessing manually.

---

## Files

| File | Description |
|------|-------------|
| `notebook.ipynb` | Main project notebook (~24 cells) |
| `pipeline_config.yaml` | Example config file for hyperparameters (generated in notebook) |

---

## Prerequisites

- Level 1 Project 04 completed, or internet access to download the housing dataset
- `scikit-learn >= 1.3`, `joblib`, `mlflow`, `pyyaml`

Install all dependencies: `pip install -r ../../requirements.txt`
