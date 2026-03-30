# ECG Anomaly Detection

---

## Research Question

Can a recurrent neural network classify cardiac arrhythmias from ECG time series with clinically acceptable sensitivity?

---

## Data Source

**PhysioNet MIT-BIH Arrhythmia Database**
- URL: https://physionet.org/content/mitdb/1.0.0/
- Licence: Open Data Commons Attribution Licence
- Download via the `wfdb` Python library:
  ```python
  import wfdb
  wfdb.dl_database('mitdb', dl_dir='data/mitdb/')
  ```
- Contents: 48 two-channel ECG recordings (~30 minutes each), sampled at 360 Hz, with beat-level annotations
- Classes: Normal (N), Left Bundle Branch Block (L), Right Bundle Branch Block (R), Atrial Premature (A), Premature Ventricular Contraction (V)

---

## Skills Covered

- Loading binary waveform files with the `wfdb` library
- Beat segmentation using R-peak annotations
- Time series normalisation (zero-mean, unit-variance per beat)
- Train/test splitting by patient record (not by beat) — critical to avoid data leakage
- PyTorch `Dataset` and `DataLoader` for sequences
- Bidirectional LSTM classifier
- Class-weighted cross-entropy loss for imbalanced datasets
- ROC curves and precision-recall curves per class
- Clinical interpretation: sensitivity/specificity tradeoff at different thresholds

---

## NZ Context

Cardiovascular disease is the leading cause of death in Aotearoa New Zealand, accounting for approximately 33% of all deaths. Te Whatu Ora (Health New Zealand) runs cardiac catheterisation laboratories in major centres and relies on automated ECG interpretation in primary care. The sensitivity vs specificity tradeoff explored in this notebook has direct clinical consequences: a missed PVC in a patient with known heart disease is a different risk level than a false positive in a healthy young person.

NZ also participates in international cardiac monitoring networks, and some rural and remote monitoring (e.g. for iwi in isolated communities) depends on telemedicine-based ECG review where automated pre-screening could reduce burden on cardiologists.

---

## Prerequisites

Level 3 Project 01 completed. Familiarity with PyTorch `Dataset`, `DataLoader`, and training loops.
