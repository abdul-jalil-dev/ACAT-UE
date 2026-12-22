# ACAT-UE: Adaptive Co-Attention with Trustworthy Uncertainty Estimation

Official repository for **ACAT-UE**, a multimodal deep learning framework for lung cancer classification using computed tomography (CT) scans and histopathology images.

## Overview

Lung cancer diagnosis benefits from complementary information obtained from different medical imaging modalities. CT scans provide radiological information, while histopathology images reveal tissue-level morphological characteristics.

ACAT-UE aims to leverage these complementary representations through an adaptive co-attention-based multimodal fusion framework. In addition to classification, the framework incorporates uncertainty estimation to support more reliable and interpretable predictions.

## Key Features

- **Multimodal Learning:** Integrates CT scan and histopathology image representations.
- **Iterative Cross-Modal Co-Attention:** Enables information exchange between modality-specific feature representations.
- **Adaptive Feature Fusion:** Combines complementary features for multimodal classification.
- **Uncertainty Estimation:** Uses Monte Carlo Dropout to quantify predictive uncertainty.
- **Visual Explainability:** Employs Grad-CAM to highlight image regions contributing to model predictions.
- **External Validation:** Evaluates the framework on independent breast cancer and COVID-19 datasets to investigate its generalizability across different medical imaging tasks.

## Framework Architecture

The ACAT-UE framework consists of the following main components:

1. **Modality-Specific Feature Extraction:** Extracts deep representations from CT and histopathology images.
2. **Iterative Cross-Modal Co-Attention:** Models interactions between the two modalities.
3. **Adaptive Multimodal Fusion:** Integrates the learned cross-modal representations.
4. **Classification:** Predicts the corresponding disease category.
5. **Uncertainty Estimation:** Applies Monte Carlo Dropout to assess predictive confidence and uncertainty.
6. **Explainability:** Uses Grad-CAM to visualize important regions associated with model predictions.

## Datasets

The framework is developed and evaluated using the following medical imaging collections:

| Dataset | Disease | Imaging Modalities |
|---|---|---|
| Dataset 1 | Lung Cancer | CT and Histopathology |
| Dataset 2 | Breast Cancer | Mammography and Ultrasound |
| Dataset 3 | COVID-19 | CT and Chest X-ray |

Detailed dataset descriptions, original sources, and references are provided in the associated research manuscript.

**Note:** The datasets are not included in this repository. Users should obtain them from their respective original sources and comply with the applicable access conditions and licences.

## Methodology

The proposed framework follows a multimodal learning pipeline:

1. Load and preprocess the input medical images.
2. Extract modality-specific deep features.
3. Learn cross-modal relationships through iterative co-attention.
4. Fuse the modality-specific representations adaptively.
5. Perform classification using the fused representation.
6. Estimate predictive uncertainty using Monte Carlo Dropout.
7. Generate Grad-CAM visualizations for model interpretability.

## Repository Structure

The source code, configuration files, and experimental implementation will be organized and released in this repository.


ACAT-UE/
├── README.md
├── requirements.txt
├── configs/
├── datasets/
├── models/
├── preprocessing/
├── training/
├── evaluation/
├── uncertainty/
├── explainability/
└── results/


## Installation

The implementation and installation instructions will be provided with the public code release.

## Usage

Instructions for dataset preparation, model training, evaluation, uncertainty estimation, and Grad-CAM visualization will be added when the source code is released.

## Reproducibility

The repository will include the necessary implementation details and experimental configurations to support reproducibility of the reported results.

## Acknowledgements

We acknowledge the original dataset creators and research communities for making the medical imaging datasets available for research purposes.
