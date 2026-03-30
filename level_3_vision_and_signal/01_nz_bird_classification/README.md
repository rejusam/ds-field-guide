# Project 01 — NZ Bird Classification

## Research question

Can we train a convolutional neural network to distinguish endemic New Zealand birds from introduced species, and does the model attend to ecologically meaningful features?

---

## Background

New Zealand's avifauna is among the most distinct in the world: roughly 70% of native bird species are found nowhere else. Approximately 33% of all NZ bird species are currently threatened or at risk, driven by predator pressure (stoats, rats, possums), habitat loss, and competition with introduced species. The Department of Conservation (DOC) uses image data from camera traps, citizen science, and aerial surveys for population monitoring. Automated species identification from photographs reduces the manual annotation burden and enables near-real-time monitoring.

This project builds a classifier using convolutional neural networks. You will first train a small CNN from random weights to understand what the architecture learns and where it fails. You will then fine-tune ResNet-18 pretrained on ImageNet and compare performance. Finally, GradCAM visualisations will let you interrogate what image regions the network uses — whether it attends to the bird itself or to habitat background.

---

## Data

**Primary source: iNaturalist NZ bird observations**

Export URL: https://www.inaturalist.org/observations/export

Filter settings:
- Location: New Zealand
- Taxon: Aves (Class)
- Quality grade: Research grade
- Media: Has photo

After export, download images and organise by species using the iNaturalist API or the `pyinaturalist` package.

**Alternative: Kaggle "New Zealand Birds" dataset**

Search https://www.kaggle.com/datasets for "New Zealand birds". Several community-maintained datasets exist with pre-organised class folders.

**Species to include (10 classes):**

| Species | Status | Notes |
|---------|--------|-------|
| Kererū (*Hemiphaga novaeseelandiae*) | Endemic, not threatened | Large wood pigeon, green/white |
| Tūī (*Prosthemadera novaeseelandiae*) | Endemic, not threatened | Honeyeater, white throat tuft |
| Kiwi (*Apteryx* spp.) | Endemic, threatened | Nocturnal; camera trap images mainly |
| Kea (*Nestor notabilis*) | Endemic, endangered | Alpine parrot |
| Kākāpō (*Strigops habroptilus*) | Endemic, critically endangered | Very few images available |
| Pūkeko (*Porphyrio melanotus*) | Native (also AU/Pacific) | Common wetland bird |
| Morepork/Ruru (*Ninox novaeseelandiae*) | Endemic, not threatened | Small owl |
| Welcome swallow (*Hirundo neoxena*) | Native self-coloniser | Aerial insectivore |
| House sparrow (*Passer domesticus*) | Introduced (1860s) | Very common |
| Common starling (*Sturnus vulgaris*) | Introduced (1862) | Iridescent plumage |

**Note on kākāpō:** Fewer than 250 individuals exist. Expect very few training images. This provides a realistic class imbalance scenario.

**Minimum recommended:** 100 images per class for meaningful training. 500+ per class for reliable transfer learning evaluation.

---

## Skills covered

- Image loading with PIL and torchvision transforms
- Custom PyTorch `Dataset` class with per-split augmentation
- `DataLoader` construction: batch size, num_workers, shuffling
- Data augmentation for natural image classification
- CNN architecture: convolutional blocks, pooling, fully connected head
- Training loop with validation and early stopping
- Confusion matrix and per-class metrics
- Transfer learning with pretrained ResNet-18
- Fine-tuning strategy: frozen backbone vs full fine-tune
- GradCAM visualisation using `torchcam`
- Error analysis and failure mode characterisation

---

## NZ context

DOC's Tiakina Ngā Manu programme uses acoustic monitoring (for kiwi calls) alongside camera traps. The Cacophony Project (https://cacophony.org.nz) is an NZ-based open-source initiative building AI classifiers for bird calls and camera trap images. This project's classification task is directly analogous to their image classification pipeline.

The endemic/introduced distinction matters ecologically: if a model cannot separate introduced house sparrows from threatened endemic species, it is not useful for conservation monitoring.

---

## Files

- `nz_bird_classification.ipynb` — main project notebook

---

## References

- He, K. et al. (2016). Deep residual learning for image recognition. *CVPR*.
- Selvaraju, R.R. et al. (2017). Grad-CAM: Visual explanations from deep networks. *ICCV*.
- Robertson, H.A. et al. (2017). *Conservation status of New Zealand birds, 2016*. DOC.
- Cacophony Project: https://cacophony.org.nz
