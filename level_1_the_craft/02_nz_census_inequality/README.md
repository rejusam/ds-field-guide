# NZ Census: Regional Inequality

---

## Research Question

Can we predict a region's deprivation quintile from demographic indicators available in the NZ Census?

This question sits at the intersection of social science and machine learning. The deprivation index encodes cumulative disadvantage — low income, overcrowding, lack of qualifications, unemployment — across geographic units. If a classifier can recover the deprivation quintile from a subset of demographic variables, that tells us something about which indicators carry the most predictive signal and whether the NZDep construction is internally consistent with the census variables it is built from.

---

## Data Sources

### Primary: Stats NZ 2018 Census
- URL: https://www.stats.govt.nz/large-datasets/csv-files-for-download/
- File: "2018 Census totals by topic – national highlights (CSV)"
- Format: CSV, no login required, freely available under Stats NZ open data licence
- Geographic unit: meshblock, area unit, territorial authority, and regional council levels available

### Supplementary: NZDep2018 Index
- Source: University of Otago, Department of Public Health
- URL: https://www.otago.ac.nz/wellington/departments/publichealth/research/hirp/otago020194.html
- The NZDep index ranks every meshblock in NZ on a 1–10 scale (1 = least deprived, 10 = most deprived), derived from nine 2018 Census variables
- The quintile version (1–5) is used in this project as the classification target

---

## Skills Covered

- Data merging on geographic identifiers (meshblock code, area unit code)
- `groupby` aggregation to construct regional-level features from meshblock data
- Handling missing values in administrative survey data
- Encoding ordinal and nominal categorical variables
- Feature engineering: rate variables from count variables (e.g., unemployment rate from employed/unemployed counts)
- Decision tree classifier (interpretable baseline)
- Random forest classifier (ensemble improvement)
- Cross-validation with `StratifiedKFold`
- Confusion matrix and classification report
- Feature importance ranking

---

## NZ Context

The NZDep (New Zealand Deprivation Index) is a small-area measure of socioeconomic deprivation constructed by the University of Otago. It stratifies all NZ meshblocks from 1 (least deprived) to 10 (most deprived) using nine census variables: income, employment, qualifications, owned/rented housing, access to telecommunications, living space, and single-parent households.

Regional disparities in NZ are substantial and well-documented:

- Auckland's eastern and southern suburbs (Manurewa, Otara, Papakura) consistently rank in decile 9–10
- Rural Northland, East Coast, and parts of the Bay of Plenty have high concentrations of deprivation
- Māori-majority communities are over-represented in high-deprivation deciles, reflecting structural inequities rather than individual characteristics
- The Wellington CBD and Queenstown rank among the least deprived areas

When a model is trained to predict deprivation quintile from demographic features, it is not "discovering" inequality — the inequality is the ground truth. The model is being used here as an analytical lens to identify which demographic signals most efficiently index deprivation.

---

## Prerequisites

- Level 1 Project 01 completed (NZ COVID-19 Waves)
- Familiarity with pandas DataFrames, basic matplotlib plots, and the concept of a classification problem
- Python environment with packages listed in `../../requirements.txt`

---

## File Structure

```
02_nz_census_inequality/
├── README.md                  (this file)
├── notebook.ipynb             (main project notebook)
└── data/                      (create this directory, add downloaded CSVs here)
    ├── census_2018_totals.csv  (download from Stats NZ link above)
    └── nzdep2018_meshblock.csv (download from Otago link above)
```

---

## Estimated Time

3–5 hours for a learner working through the notebook with their own downloaded data.

---

## References

- Atkinson, J., Salmond, C., & Crampton, P. (2019). NZDep2018 Index of Deprivation. University of Otago.
- Stats NZ (2018). 2018 Census totals by topic. Statistics New Zealand.
- Salmond, C., & Crampton, P. (2012). NZDep2006 Index of Deprivation: Research Report. University of Otago.
