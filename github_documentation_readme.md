# Multimodal MS Lesion Segmentation — Data Splitting & Preprocessing Pipeline

This repository module implements the standardized, leakage-controlled **Data Splitting** and **Preprocessing Pipeline** for the graduation project:
**"Multimodal Multiple Sclerosis Lesion Segmentation: Zero-Shot External Evaluation and Normal-WMH-Specific Failure Analysis"**.

## 1. Environment & Dependency Versions (NFR6)
All data verification, splitting, and preprocessing steps were executed on Google Colab using the following recorded library versions:
- **PyTorch:** `2.14.1+cpu`
- **MONAI:** `1.6.2`
- **NiBabel:** `5.5.0`
- **Additional libraries:** `numpy`, `pandas`, `scikit-learn`, `tqdm`

## 2. Dataset Summary & Zero-Shot Isolation
- **Source Datasets (Training, Validation, Internal Test):**
  - **MSLesSeg:** 75 unique patients, 115 scans (100% eligible, 0 excluded).
  - **3D-MR-MS:** 30 unique patients, 30 scans (100% eligible, 0 excluded; contrast-enhanced `T1WKS`/`T1c` strictly excluded).
- **External Test Dataset (`MS3SEG`):**
  - **Strictly isolated.** Not uploaded, inspected, or used during quality control, splitting, or normalization statistics estimation.

## 3. Patient-Level Partitioning Summary (TR1)
- **Splitting Strategy:** Patient-level grouped split within each source dataset (`70% Train / 15% Val / 15% Test` target proportions).
- **Splitting Seed:** `2026` (distinct from training seeds `42` and `123`).
- **Automated Leakage Check:** **Passed (0 overlapping patient IDs across partitions).**

| Dataset | Train (Patients / Scans) | Val (Patients / Scans) | Test (Patients / Scans) | Total (Patients / Scans) |
| :--- | :--- | :--- | :--- | :--- |
| **MSLesSeg** | 52 (69.3%) / 73 | 11 (14.7%) / 21 | 12 (16.0%) / 21 | 75 / 115 |
| **3D-MR-MS** | 21 (70.0%) / 21 | 4 (13.3%) / 4 | 5 (16.7%) / 5 | 30 / 30 |
| **Combined Source** | **73 (69.5%) / 94 (64.8%)** | **15 (14.3%) / 25 (17.2%)** | **17 (16.2%) / 26 (17.9%)** | **105 / 145** |

## 4. Standardized Preprocessing Pipeline (TR2)
Every scan passes through the exact same pipeline:
1. **01 Quality Check:** Verified 3D completeness, readability, absence of `NaN`/`Inf`, and binary lesion masks (`{0.0, 1.0}`).
2. **02 Align:** Reoriented all volumes to canonical `RAS` orientation and corrected the half-voxel mask header offset in `3D-MR-MS` prior to resampling.
3. **03 Skull Strip:** Applied provided `brainmask` for `3D-MR-MS` and verified pre-stripped brain region (`FLAIR > 0`) for `MSLesSeg` across all modalities.
4. **04 Resample:** Resampled anisotropic volumes (`3D-MR-MS`) to isotropic $1.0 \times 1.0 \times 1.0\text{ mm}^3$ using 3rd-order spline interpolation (`order=3`) for MRI intensities and nearest-neighbor (`order=0`) for masks. Minimum post-preprocessing volume shape is `(154, 218, 182)` (fully compatible with `96×96×96` patch extraction).
5. **05 Normalize:** Applied sequence-specific Z-score normalization within the brain mask using statistics computed **exclusively from the source training split** (`norm_stats.json`), setting non-brain voxels to `0.0`:
   - **FLAIR:** $\mu = 367.426$, $\sigma = 363.389$
   - **T1w:** $\mu = 446.180$, $\sigma = 368.121$
   - **T2w:** $\mu = 571.644$, $\sigma = 356.759$

> **Pilot Note:** Raw intensity scales differ noticeably between `MSLesSeg` (FLAIR: `414.3 ± 375.9`) and `3D-MR-MS` (FLAIR: `108.6 ± 41.6`). As planned in Section 4.2, the normalization behavior should be monitored during the source-domain feasibility pilot before freezing the final pipeline.

## 5. Repository & Output Structure
```text
MS_Project/
├── src/
│   ├── data_manager.py           # Patient-level grouped splitting & leakage verification
│   ├── run_preprocessing.py      # Full offline preprocessing (Steps 02-05) & stats freezing
│   └── transforms.py             # MONAI transforms, 4 modality configs, augmentations, & frozen external prep
├── splits/
│   ├── quality_check_manifest.csv
│   ├── split_manifest.csv
│   ├── splits.json
│   ├── norm_stats.json
│   ├── spatial_metadata_log.csv
│   └── preprocessed_splits.json  # Main manifest for training & evaluation
└── preprocessed/                 # Preprocessed NIfTI volumes (train / val / test)
```

## 6. Integration Guide for Training (`train.py`)
All four modality configurations (`FLAIR`, `T1+FLAIR`, `T2+FLAIR`, `T1+T2+FLAIR`) have been verified end-to-end with `transforms.py` (producing `(C, 96, 96, 96)` training patches with 1:1 lesion-to-background sampling inside the brain mask):

```python
import json, sys
from monai.data import Dataset, DataLoader

sys.path.append("/content/drive/MyDrive/MS_Project/src")
from transforms import get_transforms

with open("/content/drive/MyDrive/MS_Project/splits/preprocessed_splits.json") as f:
    splits = json.load(f)

# Choose one of: "FLAIR", "T1+FLAIR", "T2+FLAIR", "T1+T2+FLAIR"
cfg = "T1+T2+FLAIR"
train_ds = Dataset(data=splits["train"], transform=get_transforms(cfg, mode="train"))
val_ds   = Dataset(data=splits["val"],   transform=get_transforms(cfg, mode="val"))

train_loader = DataLoader(train_ds, batch_size=1, shuffle=True)
val_loader   = DataLoader(val_ds,   batch_size=1, shuffle=False)
```