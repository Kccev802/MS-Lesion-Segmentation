# Data Splitting & Preprocessing Handoff Report

**Project:** Multimodal Multiple Sclerosis Lesion Segmentation: Zero-Shot External Evaluation and Normal-WMH-Specific Failure Analysis  
**Stage:** Completion of Weeks 2–3 Milestones (Data Verification, Patient-Level Partitioning, & Preprocessing Pipeline)  
**Environment Versions (NFR6):** PyTorch `2.14.1+cpu`, MONAI `1.6.2`, NiBabel `5.5.0`

---

## 1. Executive Summary
Quality control, patient-level data partitioning, and the standardized preprocessing pipeline have been fully implemented and verified across all source datasets (**MSLesSeg** and **3D-MR-MS**), totaling **105 unique patients / 145 MRI scans**. In strict compliance with the zero-shot external evaluation protocol, **MS3SEG** remained completely isolated and was neither uploaded nor accessed during quality verification, data splitting, or normalization statistics estimation.

---

## 2. Quality Control & Patient-Level Partitioning (TR1)
* **Quality Check (`01 Quality Check`):** All **145 / 145** source scans passed completeness, readability, 3D geometry, and NaN/Inf checks (**0 scans excluded**). Contrast-enhanced `T1WKS` (`T1c`) volumes in `3D-MR-MS` were strictly excluded, and all reference lesion masks were verified as clean binary masks (`{0.0, 1.0}`).
* **Splitting Configuration:** Patient-level grouped splitting was performed independently within each source dataset using target proportions of `70% Train / 15% Val / 15% Test` and a dedicated splitting seed (`SPLIT_SEED = 2026`, distinct from training seeds `42` and `123`).
* **Automated Leakage Verification:** **Passed (100%)** — zero patient ID overlap across the Train, Validation, and Internal Test partitions.

| Dataset | Train (Patients / Scans) | Val (Patients / Scans) | Internal Test (Patients / Scans) | Total (Patients / Scans) |
| :--- | :--- | :--- | :--- | :--- |
| **MSLesSeg** | 52 (69.3%) / 73 | 11 (14.7%) / 21 | 12 (16.0%) / 21 | 75 / 115 |
| **3D-MR-MS** | 21 (70.0%) / 21 | 4 (13.3%) / 4 | 5 (16.7%) / 5 | 30 / 30 |
| **Combined Source** | **73 (69.5%) / 94 (64.8%)** | **15 (14.3%) / 25 (17.2%)** | **17 (16.2%) / 26 (17.9%)** | **105 / 145** |

---

## 3. Standardized Preprocessing & Verification Results (TR2)
* **Alignment & Orientation (`02 Align`):** All volumes were standardized to canonical `RAS` orientation. A systematic half-voxel origin offset in the `3D-MR-MS` lesion mask headers was detected and synchronized with the reference FLAIR affine prior to resampling.
* **Skull Stripping (`03 Skull Strip`):** Applied the provided `brainmask` across all three modalities for `3D-MR-MS` and verified the pre-stripped brain region (`FLAIR > 0`) for `MSLesSeg`, confirmed via visual slice inspection.
* **Isotropic Resampling (`04 Resample`):** Resampled anisotropic `3D-MR-MS` volumes to a uniform $1.0 \times 1.0 \times 1.0\text{ mm}^3$ grid using third-order spline interpolation (`order=3`) for MRI intensities and nearest-neighbor interpolation (`order=0`) for masks, while avoiding unnecessary resampling of `MSLesSeg`. The minimum post-preprocessing volume shape is `(154, 218, 182)`, fully compatible with the $96 \times 96 \times 96$ patch size.
* **Sequence-Specific Z-Score Normalization (`05 Normalize`):** Computed brain-region intensity statistics exclusively from the **94 source training scans** and froze them in `norm_stats.json` (non-brain voxels set to `0.0`):
  * **FLAIR:** $\mu = 367.426$, $\sigma = 363.389$
  * **T1w:** $\mu = 446.180$, $\sigma = 368.121$
  * **T2w:** $\mu = 571.644$, $\sigma = 356.759$
* **End-to-End Modality Verification (`transforms.py`):** All four predefined modality configurations (`FLAIR`, `T1+FLAIR`, `T2+FLAIR`, and `T1+T2+FLAIR`) were verified end-to-end with MONAI dictionary transforms, confirming exact channel counts (`C = 1, 2, 2, 3`), $1:1$ lesion-to-background patch sampling inside `brainmask` (`96×96×96`), binary mask preservation after spatial augmentations, and absence of `NaN`/`Inf` values.

---

## 4. Technical Note for the Feasibility Pilot
Source training statistics revealed a substantial difference in raw MRI intensity scales between the two source cohorts (e.g., FLAIR raw mean/std: `414.3 ± 375.9` in `MSLesSeg` vs. `108.6 ± 41.6` in `3D-MR-MS`). Pooled source-train Z-score normalization (Equation 4.1) has been implemented strictly as specified. Per Section 4.2, the impact of this cross-cohort intensity shift on `3D-MR-MS` validation performance should be monitored during the source-domain feasibility pilot before final pipeline freezing.

---

## 5. Deliverables Ready for Integration & Training
* **Source Code (`MS_Project/src/`):** `data_manager.py`, `run_preprocessing.py`, `transforms.py`
* **Main Training Manifest:** `MS_Project/splits/preprocessed_splits.json`
* **Verification & Governance Logs (`MS_Project/splits/`):** `quality_check_manifest.csv`, `split_manifest.csv`, `splits.json`, `norm_stats.json`, `spatial_metadata_log.csv`
* **Preprocessed Volumes (Stored Privately on Google Drive — Not for Public GitHub Upload):** `MS_Project/preprocessed/{train,val,test}/`