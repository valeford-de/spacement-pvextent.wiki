# PVExtent Vidda vs. PVExtent Tinden (v1.0 Releases)

Spacement PVExtent v1.0 offers two distinct model profiles tailored for specific operational environments:

| Feature / Metric | **PVExtent Vidda (Standard)** | **PVExtent Tinden (High-End)** |
| :--- | :--- | :--- |
| **Operational Grade** | Standard / High-Throughput | Defense- & Intelligence-Grade (Palantir AIP / NGA Level) |
| **Model Architecture** | DeepLabV3+ ResNet50 ASPP | Heterogeneous Ensemble (V5 Photometric + V6 Self-Trained) |
| **Test IoU (Sealed 421)** | **88.16%** | **89.15%** (Human inter-rater limit) |
| **Test Pixel Recall** | 93.53% | **96.32%** (-59.5% missed PV reduction) |
| **Background Specificity** | 99.02% | **99.955%** (0.045% false positive rate) |
| **Probability Calibration** | $T^* = 0.4068$ ($ECE = 0.47\%$) | $T^* = 0.4068$ ($ECE = 0.47\%$, Bayes-optimal $\tau^* = 0.25$) |
| **Test-Time Augmentation** | None (Single pass) | Dihedral $D_4$ (8-fold) + Multi-Scale Pyramid ($0.9\times, 1.0\times, 1.1\times$) |
| **Window Blending** | 2D Hann Apodization | Seamless Separable 2D Hann Apodization |
| **Uncertainty Decomposition** | Calibrated Posterior | Full Bayesian Epistemic & Aleatoric Split |
| **3D Roof Geometry** | Yes ($Z = aX+bY+c$) | Yes (True 3D Area expansion, PVGIS yield transposition) |
| **4D Temporal Tracking** | Yes (Delta accounting) | Yes (Zubau, Erweiterung, Rückbau, Bestand) |
| **Multispectral Radiometry** | RGB (3-Band) | 4-Band RGB + Near-Infrared (NIR) / CIR & Vegetation Veto |
| **Average Latency** | **~15 ms / tile** | ~180 ms / tile (Deep 8-fold dihedral ensembled) |
| **Recommended Hardware** | Apple Silicon, Modern CPU, NVIDIA (>=4GB) | Apple Silicon MPS or NVIDIA CUDA (>=8GB) |
| **CLI Flag** | `--profile vidda` | `--profile tinden` |

---

## 1. PVExtent Vidda (v1.0 Standard)

![PVExtent Vidda Banner](images/pvextent-vidda-banner.png)

### Purpose
PVExtent Vidda is designed for high-throughput screening where speed, operational simplicity, and low compute footprint are paramount.

### Ideal Use Cases
- High-throughput municipal or state-wide rooftop screening across tens of thousands of tiles.
- Local execution on standard laptops (e.g. MacBook Air or CPU-only servers).
- Real-time interactive tile-serving backends (WMS / WMTS).

---

## 2. PVExtent Tinden (v1.0 High-End)

![PVExtent Tinden Banner](images/pvextent-tinden-banner.png)

### Purpose
PVExtent Tinden is engineered for mission-critical cadastre extraction, military/intelligence surveillance, automated grid connection compliance, and high-stakes energy audits where false positives or missed panels carry significant legal or financial consequences.

### Key Capabilities
- **8-Fold Dihedral Symmetry Group ($D_4$) Averaging**: Eliminates roof orientation bias.
- **Multi-Scale Pyramid ($0.9\times, 1.0\times, 1.1\times$)**: Seamlessly captures small residential dormer panels and expansive industrial ground-mount arrays.
- **Biophysical Vegetation Veto ($\text{NDVI} > 0.35$)**: Prevents green roof (Dachbegrünung) false positives.
- **True 3D Pitch Expansion**: Computes physical mounting surface $A_{\text{true}} = A_{\text{proj}} / \cos(\theta)$.

---

## 3. CLI Invocations

```bash
# Standard High-Throughput Run
pvextent vectorize aerial_crop.png output/ --profile vidda

# High-End Mission-Critical Run
pvextent vectorize aerial_crop.png output/ --profile tinden --dsm roof_dsm.tif
```

---

## ⚠️ Liability Disclaimer / Haftungsausschluss

All outputs, models (`PVExtent Vidda`, `PVExtent Tinden`), and calculations are provided **"AS IS" WITHOUT WARRANTY OF ANY KIND**. Neither Valeford nor Spacement assumes any liability for financial, statical, building, or legal consequences resulting from the use of this software.
