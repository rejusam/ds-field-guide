# Model Cards and Health Equity Audit

---

## Research Question

How does a diabetic retinopathy screening model perform across NZ demographic subgroups, and what should a responsible model card document?

---

## Data Source

A synthetic NZ patient cohort is generated programmatically in the notebook. The cohort is calibrated to match known NZ demographic distributions (Stats NZ 2023 Census proportions) and known health inequities (higher T2DM prevalence and historically lower screening rates for Māori and Pacific peoples). No real patient data is used.

The approach mirrors the methodology in Dr Reju Sam John's open-source project:
> *AI Diagnostic Evaluation Framework — Simulation-based evaluation for AI diabetic retinopathy screening tools with equity analysis for Aotearoa New Zealand* (github.com/rejusam/ai-diagnostic-evaluation)

---

## Skills Covered

- Generating a synthetic patient cohort with realistic demographic correlations
- Stratified performance metrics: sensitivity, specificity, AUC per demographic subgroup
- Equity gap quantification: maximum disparity in sensitivity across groups
- Calibration curves: is the model equally well-calibrated for all groups?
- Fairness definitions: demographic parity, equal opportunity, equalised odds — tradeoffs
- Threshold adjustment: per-group thresholds to equalise sensitivity
- Writing a model card: structured documentation following Google's model card format
- NZDep2018 stratification as a standard practice in NZ health data analysis

---

## NZ Context

**Health equity under Te Tiriti o Waitangi:** The Crown has obligations to actively protect Māori health under Te Tiriti. Health equity analysis — not just aggregate performance — is a minimum standard for any AI system deployed in the NZ health system.

**NZDep (NZ Deprivation Index):** A standard area-level socioeconomic measure used in NZ health research and policy. NZDep quintile 5 represents the most deprived 20% of NZ areas. It is strongly correlated with health outcomes and AI model performance disparities.

**Diabetic retinopathy context:** New Zealand has approximately 250,000 people with type 2 diabetes. Māori adults have a T2DM prevalence roughly three times that of European NZ adults. Diabetic retinopathy screening is recommended annually for all T2DM patients, but screening rates are lower in rural areas and among Māori and Pacific peoples.

**Relevant published work:**
- John RS et al. (2024) — AI diagnostic evaluation framework with NZDep stratification
- The AI and Algorithm Advisory Group, Te Whatu Ora, has published guidelines on AI equity in health

---

## Prerequisites

Level 1 completed; familiarity with sklearn performance metrics.
