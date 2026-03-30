# Level 4 — Systems and Scale

Training a model is one task. Making it reliable, fair, maintainable, and usable by others is a different set of tasks — collectively called MLOps. This level covers the engineering and ethics of production data science: how to package a preprocessing pipeline so it cannot leak information, how to audit model performance across demographic groups, how to expose a model through a REST API, and how to detect when a deployed model has drifted from the distribution it was trained on.

Each project in this level treats the trained model as a starting point rather than an end product. The emphasis is on the infrastructure that surrounds the model: reproducibility, documentation, serving, and monitoring. These concerns are often underweighted in data science curricula but are almost always what separates a notebook experiment from a system that can be trusted in practice.

> Level 4 projects assume you have completed at least Level 1 and have a trained model you want to operationalise. Project 01 reuses the NZ housing dataset from Level 1 Project 04. Project 03 consumes the serialised pipeline produced in Project 01.

---

## Projects

| # | Project | Data | Key question |
|---|---------|------|--------------|
| 01 | [Building Reproducible ML Pipelines](01_ml_pipelines/) | NZ housing (Level 1 P04) | How do we prevent data leakage and package a model for reuse? |
| 02 | [Model Cards and Health Equity Audit](02_model_cards_equity/) | Synthetic NZ patient cohort | How does a DR screening model perform across NZ demographic groups? |
| 03 | [Serving a Model as an API](03_model_serving/) | Trained pipeline from P01 | How do we wrap a trained model in a REST API? |
| 04 | [Monitoring a Deployed Model](04_monitoring_drift/) | Simulated production stream | How do we detect when a model's input data or performance has shifted? |

---

## What is new at this level

| Concept | Where introduced | Notes |
|---------|-----------------|-------|
| `sklearn.pipeline.Pipeline` composition | Project 01 | Prevents leakage by design; enables single-object serialisation |
| `ColumnTransformer` | Project 01 | Applies different preprocessing to numeric vs categorical columns |
| `FunctionTransformer` | Project 01 | Wraps arbitrary Python functions as pipeline steps |
| MLflow experiment tracking | Project 01 | Logs parameters, metrics, and model artifacts across runs |
| Model cards (Google format) | Project 02 | Structured documentation of intended use, evaluation results, and limitations |
| Stratified fairness metrics | Project 02 | Sensitivity/specificity/AUC per demographic subgroup |
| NZDep equity analysis | Project 02 | Area-level deprivation stratification required under Te Tiriti |
| FastAPI + Pydantic | Project 03 | Type-safe request validation; auto-generated OpenAPI docs |
| Docker containerisation | Project 03 | Reproducible runtime environment; dependency isolation |
| Kolmogorov-Smirnov test | Project 04 | Non-parametric test for distributional shift in features |
| Population Stability Index (PSI) | Project 04 | Standard industry metric for input distribution drift |
| Evidently library | Project 04 | Automated data drift and model performance reports |
