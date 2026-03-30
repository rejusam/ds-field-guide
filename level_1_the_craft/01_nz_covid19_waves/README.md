# NZ COVID-19 Waves

---

## Research Question

How did case dynamics evolve across New Zealand's COVID-19 response, and what does exponential growth look like in real epidemiological data?

NZ's pandemic trajectory is scientifically distinctive. The country achieved sustained community elimination in June 2020 — the first OECD nation to do so — before the Delta variant forced a policy shift in late 2021 and Omicron drove the largest case waves in 2022. Working through this data gives you direct exposure to a complete epidemic lifecycle: seeding, exponential growth, intervention, suppression, and re-emergence under immune evasion.

---

## Data Source

**Our World in Data COVID-19 Dataset**
- Repository: https://github.com/owid/covid-19-data
- Direct CSV: `https://raw.githubusercontent.com/owid/covid-19-data/master/public/data/owid-covid-data.csv`
- Licence: Creative Commons BY 4.0
- Coverage: All countries, January 2020 to present, updated daily
- NZ subset: filtered on `iso_code == 'NZL'`

The notebook downloads the full dataset on first run and caches a NZ-only CSV locally. Subsequent runs load from the cache. The full file is approximately 250 MB; the NZ subset is around 500 KB.

---

## Skills Covered

- Downloading and caching a large remote CSV
- Parsing mixed-format date columns with `pandas.to_datetime`
- Auditing missing data systematically (counts, proportions, visualisation)
- Choosing a filling strategy based on the nature of each variable
- Handling data corrections (negative incidence values are correction entries, not real observations)
- Rolling statistics: 7-day smoothed incidence, rolling case-fatality ratio
- Annotating time series plots with policy events
- Log-linear regression to estimate exponential growth rates
- Interpreting a regression slope as a doubling time

---

## NZ Context

**Alert Level system (2020–2021):** NZ used a 4-level alert framework. Level 4 was the strictest lockdown in the OECD, closing all non-essential services. The country reached Level 1 (near-normal life) by June 2020, eight weeks after the first Level 4 declaration.

**Delta, August 2021:** A single case in Auckland of the Delta variant led to a national Level 4 lockdown. When it became clear Delta could not be eliminated, the government formally moved to a "Protection Framework" (traffic lights) in October 2021, marking the end of the elimination strategy.

**Omicron, 2022:** BA.1 arrived in January 2022 and BA.5 surged in mid-2022, producing NZ's largest case waves. By this point, over 95% of the eligible population had received at least one vaccine dose, substantially reducing deaths relative to case counts.

**Key dates used in this notebook:**

| Date | Event |
|------|-------|
| 2020-02-28 | First confirmed case in NZ |
| 2020-03-25 | Alert Level 4 lockdown begins |
| 2020-06-09 | Alert Level 1 — elimination achieved |
| 2021-08-17 | Delta Level 4 lockdown |
| 2021-10-04 | Traffic Light Protection Framework |
| 2022-01-16 | Omicron (BA.1) first detected |
| 2022-03-02 | Omicron widespread community transmission |

---

## Prerequisites

- Python basics: importing libraries, writing functions, for-loops
- pandas: reading a CSV, selecting columns, filtering rows
- matplotlib: creating a basic line plot

No prior statistics knowledge is required. Exponential growth and log-linear regression are introduced from first principles.
