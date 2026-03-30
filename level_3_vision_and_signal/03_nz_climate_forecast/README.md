# NZ Climate Forecasting

---

## Research Question

How well can statistical (SARIMA) and neural (LSTM) models forecast Auckland's monthly temperature, and under what conditions does the more complex model outperform the simpler one?

---

## Data Source

**NIWA CliFlo — National Climate Database**
- URL: https://cliflo.niwa.co.nz
- Requires free registration
- Station: Auckland Airport (Station 1962) — longest consistent record for central Auckland
- Variables: mean monthly temperature (°C), monthly rainfall (mm), sunshine hours
- Alternative: KNMI Climate Explorer (https://climexp.knmi.nl) — pre-processed gridded NZ data without registration

**NIWA Data Portal**
- URL: https://niwa.co.nz/climate/data
- Some gridded datasets available without registration

---

## Skills Covered

- `DatetimeIndex` with monthly frequency for time series operations
- STL decomposition: separating trend, seasonal, and residual components
- Autocorrelation (ACF) and partial autocorrelation (PACF) plots
- ADF test for stationarity
- ARIMA and SARIMA model fitting with `pmdarima.auto_arima`
- Walk-forward validation: the correct evaluation method for time series
- LSTM for sequence prediction with sliding window encoding
- Comparison table: MAE, RMSE, MAPE across models
- ENSO signal: correlation between NZ temperature and the Southern Oscillation Index

---

## NZ Context

Auckland's climate is warm-temperate oceanic (Köppen Cfb). Mean annual temperature is approximately 16°C, ranging from 10°C in winter to 23°C in summer. The climate is strongly influenced by two mechanisms:

**ENSO:** La Niña years (negative SOI) bring above-average temperatures and rainfall to northern NZ. El Niño years (positive SOI) tend to be cooler and drier in the north. This teleconnection creates multi-year predictability beyond seasonal cycles.

**Urban heat island:** Auckland's urban expansion over the 20th century has caused a measurable warming trend at the Airport station. Identifying this trend vs natural variability is a core task in the EDA.

**Extreme heat events** are increasingly relevant to public health in NZ. The 2023 Auckland floods and Cyclone Gabrielle highlighted the growing importance of accurate climate prediction for emergency management.

---

## Prerequisites

Level 3 Projects 01–02 completed. Basic familiarity with pandas `DatetimeIndex`.
