# Cross-Domain PatchCore for Real-World Visual Anomaly Detection in E-Commerce Satchel Bags

## Project Overview

This project investigates the application of PatchCore for visual anomaly detection in e-commerce handbag images. The main objective is to evaluate whether a model trained using normal company catalog images can identify potential defects in customer review images under different image conditions.

The research focuses on cross-domain visual anomaly detection, particularly the domain gap between standardized product catalog images and real-world customer photographs.

## Research Objectives

- Develop a PatchCore-based anomaly detection framework for e-commerce handbag images.
- Evaluate the effectiveness of foreground segmentation in reducing background variations.
- Compare different feature extraction and preprocessing strategies.
- Investigate the effect of input resolution and memory-bank sampling on anomaly detection performance.

## Dataset

The dataset consists of:

| Dataset | Images | Purpose |
|---|---:|---|
| Company normal images | 200 | Training |
| Customer-good images | 20 | Testing |
| Customer-defect images | 20 | Testing |
| **Total** | **240** | |

The training set contains normal product images, while the evaluation set contains customer photographs classified as good or defective.

## Methodology

The implemented framework consists of:

1. Image preprocessing: RGB conversion, resizing, and ImageNet normalization.
2. Feature extraction: Frozen pretrained ResNet18 using layer2 and layer3 features.
3. Memory-bank construction: Normal training features are sampled to construct the PatchCore memory bank.
4. Anomaly scoring: Euclidean nearest-neighbor distances are calculated between test patches and the memory bank.
5. Anomaly localization: Patch-level anomaly scores are reconstructed into spatial anomaly maps.
6. Evaluation: Image-level AUROC is used to measure anomaly detection performance.

## Experimental Results

The main controlled experiment compares six configurations:

| Experiment | Method | Image AUROC |
|---|---|---:|
| E1 | Original PatchCore RGB | 0.6525 |
| E2 | PatchCore + Mask R-CNN segmentation | **0.7325** |
| E3 | Segmentation + L2 normalization | 0.5550 |
| E4 | Controlled photometric augmentation | 0.6700 |
| E5 | Multi-view memory bank | 0.6525 |
| E6 | ResNet50 feature extractor | 0.6700 |

E2 achieved the highest AUROC among the six configurations in the controlled comparison.

A separate resolution experiment investigated 256×256, 384×384, and 512×512 input sizes. The highest AUROC in that experiment was 0.7725 at 512×512.

## Repository Contents

- `021226_Bag_PatchCore.ipynb` – Research implementation and experiments.
- `index.html` – Interactive research project website.
- `dataset-samples.png` – Dataset examples.
- `pipeline.png` – Methodology overview.
- `figure 3.png` – E2 segmentation and anomaly localization.
- `figure 4.png` – Resolution comparison.
- `figure 5.png` – E2 and E7 comparison.

## Limitations

The evaluation dataset is relatively small, consisting of 40 customer images. Therefore, the reported results should be interpreted as preliminary experimental findings. Further evaluation using a larger and more diverse dataset is needed to assess generalization.

## How to Reproduce

1. Open the Jupyter Notebook.
2. Install the required Python dependencies.
3. Prepare the dataset using the folder structure specified in the notebook.
4. Execute the notebook cells sequentially.
5. Review the experimental results and anomaly visualizations.

## Project Links

- [Interactive Research Website](https://anikbibib.github.io/cross-domain-patchcore-handbag/)
- [GitHub Repository](https://github.com/anikbibib/cross-domain-patchcore-handbag)
