# Cross-Domain PatchCore for Real-World Visual Anomaly Detection in E-Commerce Satchel Bags

An exploratory study on detecting potential defects in customer handbag photographs using PatchCore trained exclusively on normal company catalog images.

<p align="center">
  <a href="https://anikbibib.github.io/cross-domain-patchcore-handbag/">
    <strong>🌐 Open Interactive Research Website</strong>
  </a>
  |
  <a href="https://github.com/anikbibib/cross-domain-patchcore-handbag">
    <strong>GitHub Repository</strong>
  </a>
</p>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Research Objectives](#2-research-objectives)
3. [Dataset](#3-dataset)
4. [Methodology](#4-methodology)
5. [Experimental Design](#5-experimental-design)
6. [Experimental Results](#6-experimental-results)
7. [Key Findings and Discussion](#7-key-findings-and-discussion)
8. [Conclusion](#8-conclusion)
9. [Repository Structure](#9-repository-structure)
10. [Reproducibility](#10-reproducibility)
11. [Limitations](#11-limitations)
12. [References and Project Materials](#12-references-and-project-materials)

---

## 1. Project Overview

This project investigates the application of PatchCore for visual anomaly detection in e-commerce handbag images.

The central research question is:

**Can a model trained only on normal company catalog images identify potential defects in customer review photographs?**

The study focuses on the visual domain gap between standardized company product photographs and real-world customer images, which may contain different backgrounds, lighting conditions, camera angles, and image quality.

**[View Project Overview on the Website](https://anikbibib.github.io/cross-domain-patchcore-handbag/)**

## 2. Research Objectives

- Develop a PatchCore-based anomaly detection framework for e-commerce handbag images.
- Evaluate whether foreground segmentation improves anomaly detection under background variations.
- Compare different feature extraction and preprocessing configurations.
- Investigate the effects of input resolution and memory-bank sampling.
- Analyze the potential of normal-only training for post-purchase visual quality inspection.

## 3. Dataset

The dataset contains 240 images divided into training and testing groups.

| Dataset | Images | Purpose |
|---|---:|---|
| Company normal images | 200 | Training |
| Customer-good images | 20 | Testing |
| Customer-defect images | 20 | Testing |
| **Total** | **240** | |

The model is trained using normal company catalog images only. Customer photographs are used for evaluation.

**Dataset sample visualization:**  
[View Dataset Samples](dataset-samples.png)

Only selected sample images are displayed publicly. The complete customer image dataset is not distributed in this repository.

## 4. Methodology

The project implements a PatchCore-based anomaly detection pipeline.

1. **Image preprocessing:** RGB conversion, resizing, and ImageNet normalization.
2. **Feature extraction:** Frozen pretrained ResNet18 using Layer 2 and Layer 3 features.
3. **Feature fusion:** Layer 3 features are resized and combined with Layer 2 features to produce 384-dimensional patch descriptors.
4. **Memory-bank construction:** Normal training features are sampled to construct the PatchCore memory bank.
5. **Anomaly scoring:** Euclidean nearest-neighbor distances are calculated between test patches and the memory bank.
6. **Anomaly localization:** Patch-level anomaly scores are reconstructed into spatial anomaly maps.
7. **Evaluation:** Image-level AUROC is used to evaluate the separation between good and defective customer images.

**Methodology visualization:**  
[View Pipeline](pipeline.png)

## 5. Experimental Design

Seven experimental configurations were investigated.

| ID | Configuration | Purpose |
|---|---|---|
| E1 | Original RGB PatchCore | Baseline |
| E2 | PatchCore + Mask R-CNN segmentation | Reduce background variation |
| E3 | E2 + L2 feature normalization | Evaluate normalized feature descriptors |
| E4 | Controlled photometric augmentation | Test training-image variation |
| E5 | Multi-view normal memory bank | Represent different product views |
| E6 | ResNet50 feature extractor | Compare backbone architectures |
| E7 | rembg U²-Net background removal | Compare another background-removal approach |

E1–E6 form the main controlled comparison. E7 is a separate background-removal experiment.

## 6. Experimental Results

### 6.1 Main Comparison: E1–E6

| Experiment | Configuration | Image AUROC |
|---|---|---:|
| E1 | Original RGB PatchCore | 0.6525 |
| E2 | Mask R-CNN segmentation | **0.7325** |
| E3 | Segmentation + L2 normalization | 0.5550 |
| E4 | Photometric augmentation | 0.6700 |
| E5 | Multi-view memory bank | 0.6525 |
| E6 | ResNet50 feature extractor | 0.6700 |

E2 achieved the highest AUROC in the main controlled comparison.

**Result files:**
- [Final E1–E6 Comparison](results/Final_E1_E6_Comparison.csv)
- [Stage 1 Results](results/Stage1_E1_E3_results.csv)

### 6.2 Input Resolution Experiment

A separate experiment evaluated the effect of input resolution using the E2 configuration.

| Resolution | Image AUROC |
|---|---:|
| 256 × 256 | 0.7200 |
| 384 × 384 | 0.7275 |
| 512 × 512 | **0.7725** |

The 512 × 512 configuration achieved the highest AUROC in this resolution experiment, with increased computational time and memory requirements.

[View Resolution Experiment Figure](figure%204.png)

### 6.3 Background Removal Comparison: E2 vs E7

The separate E7 experiment evaluated rembg U²-Net background removal.

| Configuration | Image AUROC |
|---|---:|
| E2 – Mask R-CNN segmentation | **0.7325** |
| E7 – rembg U²-Net | 0.5975 |

In this experimental setup, Mask R-CNN segmentation performed better than rembg background removal.

[View E2 vs E7 Comparison](figure%205.png)

### 6.4 Additional Experimental Data

The repository includes additional CSV outputs:

- [PatchCore Sampling Experiment](results/PatchCore_Sampling_Experiment.csv)
- [Customer Prediction Results](results/patchcore_customer_results.csv)
- [Experiment Summary](results/patchcore_experiment_summary.csv)

## 7. Key Findings and Discussion

The main findings are:

- **Foreground segmentation helped:** E2 improved AUROC from 0.6525 to 0.7325 compared with the original RGB baseline.
- **L2 normalization reduced performance:** E3 achieved an AUROC of 0.5550.
- **Other configurations did not outperform E2:** Photometric augmentation, multi-view memory bank, and ResNet50 did not achieve a higher AUROC.
- **Higher resolution showed potential:** The separate 512 × 512 experiment achieved an AUROC of 0.7725, but required more time and memory.
- **Segmentation approaches matter:** Mask R-CNN outperformed rembg U²-Net in the evaluated setup.

These findings are specific to the current dataset and experimental protocol and should not be interpreted as universal conclusions.

## 8. Conclusion

PatchCore trained exclusively on normal company catalog images demonstrated promising preliminary potential for identifying defective handbag images from customer reviews.

The best configuration in the E1–E6 controlled comparison was E2, which combined PatchCore with Mask R-CNN foreground segmentation and achieved an image-level AUROC of 0.7325.

The results suggest that reducing background variation can improve cross-domain anomaly detection in this exploratory e-commerce application.

The project evaluates an established anomaly detection method and does not claim to introduce a new algorithm.

## 9. Repository Structure

```text
cross-domain-patchcore-handbag/
│
├── 021226_Bag_PatchCore.ipynb
├── index.html
├── README.md
├── dataset-samples.png
├── pipeline.png
├── figure 3.png
├── figure 4.png
├── figure 5.png
│
├── ppt/
│   ├── 1148904_Anik_PatchCore_Final_Presentation.pptx
│   ├── 1148904_Anik_PatchCore_Final_Presentation.pdf
│   └── README.md
│
└── results/
    ├── Final_E1_E6_Comparison.csv
    ├── Stage1_E1_E3_results.csv
    ├── PatchCore_Sampling_Experiment.csv
    ├── patchcore_customer_results.csv
    └── patchcore_experiment_summary.csv
```

## 10. Reproducibility

The main implementation and experimental workflow are provided in the Jupyter Notebook.

**[Open the PatchCore Notebook](021226_Bag_PatchCore.ipynb)**

To reproduce the experiments:

1. Open the notebook in Google Colab or a compatible Jupyter environment.
2. Install the required Python dependencies.
3. Prepare the dataset according to the folder structure used in the notebook.
4. Execute the notebook cells sequentially.
5. Review the evaluation metrics, CSV outputs, and anomaly visualizations.

## 11. Limitations

This study has several limitations:

- The evaluation dataset contains only 40 customer images.
- The experiments focus on one handbag product category.
- Customer photographs contain variations in lighting, background, camera angle, and image quality.
- The results are preliminary and require validation using a larger and more diverse dataset.
- Image-level AUROC does not establish pixel-level defect localization accuracy.

Further research should evaluate the framework using more products, additional defect types, and a larger independent test dataset.

## 12. References and Project Materials

### Project Resources

- [Interactive Research Website](https://anikbibib.github.io/cross-domain-patchcore-handbag/)
- [GitHub Repository](https://github.com/anikbibib/cross-domain-patchcore-handbag)
- [PatchCore Implementation Notebook](021226_Bag_PatchCore.ipynb)
- [Final Presentation – PPTX](ppt/1148904_Anik_PatchCore_Final_Presentation.pptx)
- [Final Presentation – PDF](ppt/1148904_Anik_PatchCore_Final_Presentation.pdf)
- [Experimental Results Folder](results/)

### Main References

- Roth, K., et al. (2022). *Towards Total Recall in Industrial Anomaly Detection*. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).
- Bergmann, P., et al. (2019). *MVTec AD—A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection*. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).

---

**Project:** EEB532 – Pattern Recognition  
**Institution:** Yuan Ze University  
**Researcher:** Anik Nur Habyba
