# Monitoring a Deployed Model

---

## Research Question

How do we detect when a deployed model's input data or performance has shifted, and what should trigger a retraining or rollback decision?

---

## Data Source

A simulated production stream is generated programmatically in the notebook. Three phases are designed:
1. Stable period (weeks 1–4): data matches training distribution
2. Covariate shift (weeks 5–8): input feature distributions change (e.g. seasonal demographics shift)
3. Concept drift (weeks 9–12): the relationship between features and outcome changes (e.g. pandemic changes disease presentation)

---

## Skills Covered

- Kolmogorov-Smirnov test for detecting univariate feature drift
- Population Stability Index (PSI): the standard metric in production ML monitoring
- Evidently library: automated drift and performance reports
- Monitoring without ground-truth labels: proxy metrics (prediction distribution, confidence shift)
- Designing a monitoring loop: apply tests to rolling windows
- Alert thresholds: PSI < 0.1 (no action), 0.1–0.2 (investigate), > 0.2 (act)
- Response playbook: what to do when drift is detected

---

## NZ Context

Model drift is particularly relevant in NZ health settings where:

- **Seasonal patterns:** flu and respiratory illness presentations shift substantially between NZ winter (June–August) and summer, affecting any model trained on annual data
- **COVID-19 evolution:** Omicron BA.1, BA.2, and BA.5 presented differently to earlier variants, causing models trained on Delta-era data to underperform within months
- **Population ageing:** the NZ population is ageing, shifting the demographic profile of patients over multi-year timescales
- **Policy changes:** changes to eligibility criteria or screening protocols change who appears in the data, creating distribution shift without any real-world health change

The Evidently library's open-source reports are well-suited to the small data science teams operating in NZ's health system.

---

## Prerequisites

Level 4 Projects 01–03 completed. Familiarity with sklearn pipelines and pandas DataFrames.
