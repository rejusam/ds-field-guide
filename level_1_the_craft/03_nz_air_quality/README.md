# NZ Air Quality — Predicting PM2.5 Concentrations

---

## Research Question

Which weather variables best predict next-day PM2.5 concentrations in Auckland, and how much explanatory power does a linear regression model have once multicollinearity is addressed?

PM2.5 (particulate matter with aerodynamic diameter ≤ 2.5 μm) is the air pollutant most strongly associated with cardiovascular and respiratory mortality in the epidemiological literature. Understanding its meteorological drivers allows short-term forecasting, which supports public health advisories. This project builds and diagnoses a multiple linear regression model for next-day PM2.5.

---

## Data Sources

### Primary: Auckland Council Air Quality Data
- Portal: https://data.aucklandcouncil.govt.nz
- Search for "air quality monitoring" — hourly and daily PM2.5 CSVs are available for multiple monitoring stations
- Key stations: Henderson, Penrose, Takapuna, Queen Street (Central)
- No login required for most historical downloads

### Weather Data: NIWA CliFlo
- URL: https://cliflo.niwa.co.nz
- Free registration required for historical data access
- Recommended variables: wind speed, wind direction, temperature, relative humidity, atmospheric pressure, rainfall
- Station: Auckland Airport (station ID 01060) or Albert Park (01050) for central Auckland

### Alternative: MfE Environmental Indicators
- URL: https://www.mfe.govt.nz/publications/environmental-reporting
- The Ministry for the Environment publishes annual air quality indicator CSVs covering all NZ monitoring sites

---

## Skills Covered

- Parsing datetime strings and constructing a DatetimeIndex
- Merging two time series datasets on a daily date key
- Diagnosing and handling sensor dropouts (extended runs of identical values or implausibly low readings)
- Missing value strategy for concentration data: why forward-fill is inappropriate and what to use instead
- Seasonal EDA: violin plots of PM2.5 by calendar month
- Pearson and Spearman correlation between PM2.5 and weather variables
- Outlier detection using the IQR method and z-score
- Lag feature construction (previous-day PM2.5, previous-day wind speed)
- Interaction feature engineering (temperature × humidity)
- Variance Inflation Factor (VIF) to detect multicollinearity
- Multiple linear regression using `statsmodels` OLS for full diagnostic output
- Residual vs. fitted plot, Q-Q plot, Durbin-Watson statistic
- RMSE and R² interpretation in a physical science context
- Coefficient interpretation: comparing standardised vs. unstandardised coefficients

---

## NZ Context

Auckland's PM2.5 profile differs from Northern Hemisphere cities in several respects:

- **Topography and sea breezes:** The Waitemata and Manukau Harbours create competing sea breeze patterns that influence pollution ventilation. On days when sea breezes are suppressed (calm, anticyclonic conditions), PM2.5 accumulates.
- **Winter inversions:** Temperature inversions are common in winter (June–August), trapping cold surface air and any pollutants beneath a warm layer. This produces the highest PM2.5 readings of the year in Auckland and is particularly pronounced in the Manukau basin.
- **Wood-burning heaters:** Provincial NZ towns (Hamilton, Rotorua, Christchurch) experience severe PM2.5 in winter from domestic wood burning. Christchurch in particular has internationally notable winter air quality events.
- **Traffic corridor:** The SH1 motorway corridor running through central Auckland and its proximity to monitoring stations such as Penrose is a major source of traffic-related PM2.5.
- **Low background:** On high-wind days, Auckland PM2.5 can approach background Southern Ocean values (< 5 μg/m³), which rarely occurs in European or Asian cities.

The WHO guideline for PM2.5 is a 24-hour mean of 15 μg/m³ (2021 revision). Auckland frequently exceeds this in winter.

---

## Prerequisites

- Level 1 Project 01 (NZ COVID-19 Waves) and Project 02 (NZ Census Inequality) completed
- Familiarity with time series data structures (DatetimeIndex, resample)
- Basic understanding of linear regression from a statistics course
- Python environment with packages listed in `../../requirements.txt`
  - Additional package required: `statsmodels` (install with `pip install statsmodels`)

---

## File Structure

```
03_nz_air_quality/
├── README.md                     (this file)
├── notebook.ipynb                (main project notebook)
└── data/                         (create this directory, add downloaded CSVs here)
    ├── auckland_pm25_daily.csv   (download from Auckland Council open data)
    └── auckland_weather_daily.csv (download from NIWA CliFlo)
```

---

## Estimated Time

4–6 hours, including time for registration and data download from CliFlo.

---

## References

- Hameyani, A., et al. (2019). Health effects of PM2.5 — a systematic review. *Environmental Research*, 168, 101–113.
- NIWA (2023). CliFlo: NIWA's National Climate Database. https://cliflo.niwa.co.nz
- Auckland Council (2023). Air Quality Monitoring. https://data.aucklandcouncil.govt.nz
- Ministry for the Environment (2022). New Zealand's Environmental Reporting Series: Air domain.
- WHO (2021). WHO global air quality guidelines: particulate matter (PM2.5 and PM10). World Health Organization.
