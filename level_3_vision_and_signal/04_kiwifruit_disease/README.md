# Kiwifruit Disease Detection

---

## Research Question

Can transfer learning identify foliar diseases in kiwifruit images, and what image regions does the model attend to?

---

## Data Source

**Kaggle Plant Pathology 2021**
- Competition: https://www.kaggle.com/competitions/plant-pathology-2021-fgvc8
- Contains ~18,600 training images of apple leaves across multiple disease categories
- Classes overlap with common kiwifruit diseases: healthy, scab, rust, complex (multiple diseases)

**NZ-specific context:** The exact dataset for Psa (Pseudomonas syringae pv. actinidiae), the bacterial canker that cost NZ kiwifruit growers ~$900M from 2010, is not publicly available in a machine-learning-ready form. Use the Plant Pathology dataset as a methodological template; the transfer learning and interpretability methods are directly applicable to any plant disease detection task.

Download:
```bash
pip install kaggle
kaggle competitions download -c plant-pathology-2021-fgvc8 -p data/
```

---

## Skills Covered

- Multi-label classification: a leaf can have multiple simultaneous diseases
- PyTorch custom `Dataset` for image + multi-hot label loading
- Data augmentation strategy for plant pathology (what augmentations are biologically valid?)
- Transfer learning with EfficientNet-B0 via the `timm` library
- Sigmoid output + binary cross-entropy for multi-label problems
- Per-class F1 optimisation: finding the best threshold per class independently
- GradCAM: visualising what the network attends to, and checking whether it aligns with lesion regions
- Mean Average Precision (mAP) as the primary evaluation metric

---

## NZ Context

Kiwifruit (kiwi fruit) is one of New Zealand's most valuable horticultural exports, generating ~NZD 2 billion per year. The Psa epidemic (2010–2014) was the largest biosecurity incident in NZ horticultural history. Zespri (the NZ kiwifruit marketing cooperative) and Plant & Food Research NZ have active programmes in automated disease detection. The Bay of Plenty region, which produces ~80% of NZ's kiwifruit, has networks of weather and crop-monitoring sensors.

Beyond kiwifruit, the methods in this project apply to:
- New Zealand wine grape disease detection (Botrytis, powdery mildew)
- Avocado leaf spotting in Northland
- Onion purple blotch in Hawke's Bay

---

## Prerequisites

Level 3 Projects 01–03 completed. PyTorch `Dataset` / `DataLoader` / training loop from Project 01.
