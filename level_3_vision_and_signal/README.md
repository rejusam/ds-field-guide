# Level 3 — Vision and Signal

## Overview

Levels 1 and 2 worked with structured tabular data and text. Level 3 introduces two data modalities that require fundamentally different representations: images and temporal signals. Neither fits naturally into a feature matrix of independent columns. Images carry spatial structure — nearby pixels are correlated, and the same pattern can appear at different locations. Time series carry temporal structure — the value at time *t* depends on values at *t-1*, *t-2*, and further lags. Models that ignore these structures leave substantial information unused.

The four projects in this level span computer vision and time series analysis, with applications drawn from NZ ecology, clinical medicine, climate science, and primary industry.

---

## Computational requirements

Level 3 is heavier than Levels 1 and 2. Neural network training on images and sequences is the primary bottleneck.

- **GPU access accelerates training significantly.** If you have a CUDA-capable GPU or access to Google Colab (free tier provides a T4), use it for projects 1 and 4.
- **All notebooks complete on CPU.** Expect 15–45 minutes for CNN and LSTM training on CPU depending on dataset size and hardware. Project 3 (climate forecasting with ARIMA) is CPU-friendly throughout.
- **RAM:** 8 GB is workable; 16 GB is comfortable for image datasets.
- **Disk:** Projects 1 and 4 (image datasets) require 1–5 GB depending on the dataset used.

Batch sizes and epoch counts in the notebooks are set conservatively for CPU completion. Increase them if GPU is available.

---

## Projects

| # | Project | Modality | Key Methods | NZ Context |
|---|---------|----------|-------------|------------|
| 01 | NZ Bird Classification | Images | CNN from scratch, transfer learning (ResNet-18), GradCAM | Endemic vs introduced species; DOC monitoring |
| 02 | ECG Anomaly Detection | 1D time series | Beat segmentation, bidirectional LSTM, ROC/PR curves | Cardiovascular disease; clinical sensitivity/specificity tradeoff |
| 03 | NZ Climate Forecasting | Temporal | STL decomposition, ARIMA, SARIMA, LSTM, walk-forward validation | NIWA Auckland station data; ENSO influence on NZ climate |
| 04 | Kiwifruit Disease Detection | Images | Transfer learning (EfficientNet-B0), multi-label classification, focal loss, GradCAM | Psa bacterial canker; NZ kiwifruit export industry |

---

## What is new at this level

**Convolutional layers.** A convolutional layer applies a learned filter across spatial positions, producing a feature map that encodes local patterns (edges, textures, shapes). Stacking convolutional layers builds hierarchical representations: early layers detect edges, later layers detect object parts. This spatial weight sharing is what makes CNNs parameter-efficient for images.

**Recurrent networks (LSTM).** Long Short-Term Memory networks maintain a hidden state that accumulates information across time steps. The gating mechanism (input, forget, output gates) allows the network to selectively retain or discard information — addressing the vanishing gradient problem of vanilla RNNs. Bidirectional LSTMs process the sequence in both directions, useful when future context is available at training time.

**Transfer learning.** Training a deep network from random weights requires large datasets and long training times. Transfer learning starts from weights already trained on a large dataset (typically ImageNet for vision tasks). The early layers, which encode general visual features, are frozen or fine-tuned with a low learning rate. Only the final classification head is trained from scratch. This works because low-level visual features (edges, textures) transfer across domains.

**Time series decomposition.** A time series can often be decomposed into a trend component (long-run direction), a seasonal component (periodic pattern at a known frequency), and a residual (what remains). STL decomposition (Seasonal and Trend decomposition using Loess) is a robust method that handles changing seasonal strength. Understanding these components is prerequisite to choosing an appropriate forecasting model.

---

## Recommended background

Before starting Level 3, you should be comfortable with:

- PyTorch tensor operations and autograd (Level 2 neural network projects)
- Train/val/test splitting and cross-validation
- Classification metrics: accuracy, precision, recall, F1, ROC-AUC
- Basic pandas time series indexing (DatetimeIndex, resampling)

---

## Dependencies

All required packages are listed in the repository root `requirements.txt` and `environment.yml`. Key additions at this level:

```
torch >= 2.0
torchvision >= 0.15
timm >= 0.9
wfdb >= 4.1
statsmodels >= 0.14
pmdarima >= 2.0
torchcam >= 0.3
Pillow >= 10.0
```

Install with:
```bash
pip install -r requirements.txt
```
or
```bash
conda env create -f environment.yml
```
