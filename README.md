

**Source-Retaining Domain Calibration for Cross-Dataset Blood-Cell Morphology Recognition**

## Overview

MicroMorph-QCNet-SRDC is a research framework for robust five-class white blood cell morphology classification across source and external microscopy datasets. The framework evaluates whether models trained on the Peripheral Blood Cell dataset can generalise to external white blood cell datasets collected under different imaging, staining, and acquisition conditions.

The classification task is standardised into five leukocyte classes: basophil, eosinophil, lymphocyte, monocyte, and neutrophil. The pipeline includes dataset downloading, label indexing, MD5 duplicate removal, balanced splitting, PBC-only training, external zero-shot testing, image-quality stress testing, external-only calibration, and Source-Retaining Dual-Domain Calibration.

## Motivation

Clean within-dataset accuracy alone is not sufficient for biomedical image classification. A model may perform well on a curated source dataset but fail when evaluated on external images from a different domain. This project therefore assesses source-domain performance, external-domain transfer, robustness to image-quality degradation, calibration behaviour, and source-domain retention after adaptation.

## Method

The framework first trains multiple candidate CNN and transformer-based models on the PBC source dataset. These models are evaluated on PBC validation, PBC locked test, external locked test, and stress-perturbed PBC test sets.

The main contribution is Source-Retaining Dual-Domain Calibration (SRDC). Unlike external-only calibration, which may improve external-domain performance but reduce source-domain performance, SRDC combines labelled external calibration samples, PBC rehearsal samples, and teacher-student distillation from the frozen PBC-trained model. This helps the calibrated model adapt to the external domain while preserving source-domain decision behaviour.

Model selection uses the harmonic mean of PBC validation macro-F1 and external validation macro-F1, encouraging balanced performance across both domains.

## Model Backbones

The framework compares five modern deep learning backbones:

- Swin-Tiny
- ConvNeXt-Tiny
- MaxViT-Tiny
- DeiT-Small
- EfficientNetV2-B0

## Datasets

The datasets are downloaded automatically using `kagglehub`.

### Source Dataset

Peripheral Blood Cell Dataset

- Kaggle handle: `bzhbzh35/peripheral-blood-cell`
- Dataset link: https://www.kaggle.com/datasets/bzhbzh35/peripheral-blood-cell

### External Dataset Candidates

White Blood Cells Dataset

- Kaggle handle: `masoudnickparvar/white-blood-cells-dataset`
- Dataset link: https://www.kaggle.com/datasets/masoudnickparvar/white-blood-cells-dataset

Raabin-WBC Microscopic Blood Cell Dataset

- Kaggle handle: `oulabspring/raabinwbc-microscopic-blood-cell-dataset`
- Dataset link: https://www.kaggle.com/datasets/oulabspring/raabinwbc-microscopic-blood-cell-dataset

The code automatically checks the external datasets and selects the first dataset containing the required five overlapping leukocyte classes.


All image sets are deduplicated using MD5 hashing before balanced splitting.

## Key Features

- Five-class PBC-to-external WBC classification protocol
- Balanced source and external locked-test evaluation
- MD5-based duplicate image removal
- CNN and transformer backbone comparison
- External zero-shot generalisation testing
- Image-quality stress robustness analysis
- External-only calibration baseline
- Source-Retaining Dual-Domain Calibration with rehearsal and distillation
- Final source-vs-external adaptation comparison
- Confusion matrices, classification reports, and comparative plots

## Evaluation Metrics

The framework reports accuracy, balanced accuracy, macro-F1, weighted-F1, macro precision, macro recall, macro ROC-AUC, macro PR-AUC, expected calibration error, confusion matrices, and per-class classification reports.

Macro-F1 is used as a key metric because the task requires balanced performance across all leukocyte classes.

