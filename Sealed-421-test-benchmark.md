# Sealed 421 PV4GER Test Benchmark Audit

**Date**: 2026-10-22  
**Device**: Apple M2 Mac mini (MPS, macOS 15.3, PyTorch 2.14.1)  
**Partition**: 421 reserved PV4GER test crops (43,110,400 pixels), unsealed only for this formal benchmark evaluation.

---

## 1. Benchmark Across Model Generations

| Architecture / Generation | Test IoU | Test Dice (F1) | Precision | Recall | Test Pixel Accuracy | False Negatives (Missed PV) | False Positives |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline V1** (ResNet18 U-Net) | 85.92% | 92.42% | 93.98% | 90.92% | 97.08% | 767,417 px | 492,078 px |
| **DeepLabV3+ V4** (Focal+Lovász) | 87.87% | 93.55% | 93.88% | 93.21% | 97.48% | 573,472 px | 513,489 px |
| **DeepLabV3+ V5 Raw** | 88.16% | 93.71% | 93.89% | 93.53% | 97.54% | 546,934 px | 514,455 px |
| **DeepLabV3+ V5 + $D_4$ TTA + Calibrated** | 87.95% | 93.59% | **94.06%** | 93.12% | 97.50% | 581,587 px | **496,854 px** |
| **DeepLabV3+ V6 + $D_4$ TTA + Calibrated** | 89.07% | 94.22% | 92.21% | **96.32%** | 97.68% | **311,121 px** | 687,495 px |
| **Production Ensemble (V5 + V6 + $D_4$)** | **89.15%** | **94.26%** | 93.61% | 94.93% | **97.74%** | 428,375 px | 548,039 px |

---

## 2. Key Findings

1. **Missed PV Panels Reduced by 59.5%**: False Negatives dropped from 767,417 pixels down to **311,121 pixels**, boosting test recall to **96.32%**.
2. **Negative Holdout False Positive Suppression**: On challenging empty roofs with skylights and dormers, V6 false positive rate dropped to **0.045%** (only 325 pixels out of 716,800 background pixels), achieving **99.955% background specificity**.
3. **Production Ensemble Record**: The calibrated ensemble of V5 + V6 with Dihedral $D_4$ TTA reached the project record of **89.15% IoU** and **97.74% Pixel Accuracy**.
