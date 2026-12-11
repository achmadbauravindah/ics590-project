# Feature Adaptation and Preservation for Breast Ultrasound Lesion Segmentation

Research code accompanying the ICS 590 term paper, *Investigating Feature Adaptation and Preservation for Domain-Generalizable Breast Ultrasound Lesion Segmentation* (Achmad Bauravindah, KFUPM).

The experiments investigate ultrasound-specific residual adaptation and direct access to intermediate frozen SAM features in a reconstructed SAM–Swin segmentation network. The DSATNet-style and CMT-BUSNet implementations are independent reproductions, not official author implementations. BUSI informed architecture development; its evaluation is exploratory, not an untouched confirmatory test.

## Quick demonstration — one notebook and a visible data folder

All demo code is in `demo/Runnable_Code.ipynb`. The eight original real image–mask pairs are in `demo/data/`, with `train/`, `validation/` and `external/` splits, each containing `images/` and `masks/`. The notebook reads `demo/data/manifest.csv` directly; the CSV records source filenames, labels and hashes. Neither image bytes nor the CSV contents are embedded in the notebook. The PNG checksums are verified against the external manifest. The demo is organized into short, explained sections with no inline CSV or image payload.

- Local Jupyter: extract the ZIP, open `demo/Runnable_Code.ipynb`, and Run All. Keep the data folder beside the notebook (or set `DATA_DIR`).
- Colab: upload/open the notebook, then Run All. If the folder is missing, upload the complete repository ZIP or `BUS_Demo_Data.zip` when prompted. No Drive mount is required.

The eight images comprise four BUS-BRA training images, two BUS-BRA validation images from separate case-prefix groups, and two BUSI external images, balanced between benign and malignant within each split. The quick mode runs one epoch per configuration at 64 × 64 using lightweight encoder substitutes and the original Phase 2D fusion, decoder, adaptation, preservation and loss blocks. D0, D1, D2, D3 and the A1-style variant are supported. Use `VARIANTS = ["D0", "D1"]` for a shorter demonstration. Results are displayed inline and exported to timestamped directories under `bus_demo_outputs/`.

The default CPU notebook was tested locally with the separate dataset folder. Colab and the optional real-encoder CUDA mode have not been tested here. To use actual SAM and Swin encoders, set `ENCODER_MODE = "real"` and select a compatible CUDA GPU runtime; the notebook handles missing dependencies and pretrained weights. The demonstration does not train CMT-BUSNet or multiscale variants and does not reproduce paper metrics. Its tiny dataset and shortened training are not suitable for benchmarking or clinical use.

For archive-based execution, set `DATA_SOURCE = "archives"` and specify `BUS_BRA_ZIP` and `BUSI_ZIP` in the configuration cell. Keep `demo/data/manifest.csv` available even when reading directly from the original archives. See the redistribution instructions in the notebook before public release.

## Repository contents

| Folder | Notebook | Role |
|---|---|---|
| 01_Main_Experiments | DSATNet_A0_5Fold_Deterministic_Colab_FixedSeed45.ipynb | Fixed-seed DSAT-style baseline |
| 01_Main_Experiments | UA_DSAT_A1_5Fold_Deterministic_Colab_FixedSeed45.ipynb | Fixed-seed residual adaptation |
| 01_Main_Experiments | Phase2D_Lesion_Discriminative_Feature_Preservation.ipynb | Controlled D0–D3 ablation, Fold 2 |
| 01_Main_Experiments | DSAT_D1_5Fold_Deterministic_Colab.ipynb | Extended five-fold D1 evaluation |
| 02_Preliminary_Experiments | CMTBUSNet_CMT_Protocol_AUDITED_same_pipeline.ipynb | CMT-BUSNet reference |
| 02_Preliminary_Experiments | DSATNet_CMT_Protocol_AUDITED_v3.ipynb | Preliminary DSAT baseline |
| 02_Preliminary_Experiments | UA_DSAT_CMT_Protocol_AUDITED.ipynb | Preliminary ultrasound adaptation |
| 02_Preliminary_Experiments | MS_DSAT_CMT_Protocol_AUDITED.ipynb | Multiscale decoder |
| 02_Preliminary_Experiments | UA_MS_DSAT_CMT_Protocol_AUDITED.ipynb | Combined adaptation and multiscale decoding |
| demo | Runnable_Code.ipynb | Single notebook with separate `demo/data/` folder |
| manifests | 01_source_split.csv | Original Fold 2 inner train/validation and outer held-out membership |
| manifests | 09_persistent_case_catalog.csv | Original 647-image diagnostic catalogue; 47 persistent cases |
| provenance | notebook_sources.json, manifest_sha256.json | Source archive names, SHA-256 hashes, edited cell indices |

The repository contains the nine selected research notebooks, not the complete set of supporting diagnostic/refinement notebooks. The saved catalogue allows the controlled ablation to run without rerunning the earlier failure analysis. Recreating the catalogue itself, the original feature-probe analysis, and local/risk-aware refinement results would require additional supporting code. The exact checkpoint association of the historical UA-DSAT notebook has not been independently established.

## Full research experiments (GPU)

### 1. Environment

Use a fresh GPU kernel for each notebook, with a BF16-capable NVIDIA GPU for the deterministic experiments and controlled ablation. Install PyTorch/torchvision matched to your CUDA environment first, then install the supporting packages:

```bash
python -m pip install -r requirements.txt
```

The notebooks retain their original package installation cells. The deterministic notebooks require Albumentations 2.0.8 and SAM commit `6fdee8f2727f4506cfbbe553e23b895e27956588`. The historical preliminary notebooks originally installed some packages without version pins; installing current packages may not recreate their historical execution environments. For CMT-BUSNet, `mamba-ssm` and `causal-conv1d` must be installed with a CUDA-compatible build (see its installation cell); the original code requires real Mamba. No fallback architecture is substituted. The full GPU experiments have not been rerun after the portability changes. The paper documents differences in GPU, cuDNN, OpenCV and augmented training inputs across the original extended runs; identical metrics across different environments are not guaranteed.

### 2. Data and weights

Obtain the original datasets from their respective sources, subject to their terms:

- BUS-BRA: https://doi.org/10.5281/zenodo.8231412 (dataset paper: https://doi.org/10.1002/mp.16812).
- BUSI: Al-Dhabyani et al., *Dataset of breast ultrasound images*, https://doi.org/10.1016/j.dib.2019.104863. Use the archive containing the `benign`, `malignant`, and `normal` folders with their original image/mask names. The notebooks exclude normal images and expect 647 lesion images.
- SAM ViT-B checkpoint: https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth. Phase 2D checks the original SHA-256 digest `ec2df62732614e57411cdcf32a23ffdf28910380d03139ee0f4fcbe91eb8c912`.

Use the following workspace layout (workspace is excluded by `.gitignore`):

```text
workspace/
  Datasets/
    BUSBRA.zip
    Dataset_BUSI.zip
  pretrained_models/
    sam_vit_b_01ec64.pth
```

The original BUS-BRA archive must contain `bus_data.csv`, `5-fold-cv.csv`, `Images/` and `Masks/` (or `Mask/`). The deterministic notebooks check the original 1,875 records, source membership fingerprints and external image/mask manifest. The controlled D0–D3 notebook also checks the original inner split and 47-case catalogue. Do not substitute the tiny demo data for these files or disable the research checks. The two original manifest CSVs are provided verbatim. Case prefixes are grouping proxies, not independently verified patient IDs.

### 3. Configurable paths

The repository defaults to its own `workspace/` directory. For a workspace elsewhere, set environment variables in a cell **before** the notebook setup cell (and before CUDA initialization). For example, in local Jupyter:

```python
import os
os.environ['BUS_REPO_ROOT'] = '/absolute/path/to/BUS_Feature_Adaptation_Preservation'
os.environ['BUS_PROJECT_ROOT'] = '/absolute/path/to/workspace'
```

In Colab, if using a Google Drive workspace, set `BUS_MOUNT_DRIVE=1`, `BUS_REPO_ROOT` to the repository directory (e.g. `/content/BUS_Feature_Adaptation_Preservation`), and `BUS_PROJECT_ROOT` to your own mounted workspace. The repository manifests remain separate from the workspace. If running locally, leave `BUS_MOUNT_DRIVE` unset. Cache and results are written into the configured workspace. Run research notebooks sequentially: the preliminary notebooks use a shared extraction cache. New runs have timestamped output folders rather than overwriting old results.

### 4. Run order and protocol

1. Preliminary models (five notebooks) if reproducing the preliminary results and multiscale comparison. They retain the original fold-dependent random-seed policy and 100 maximum epochs with patience 30.
2. Fixed-seed A0 and A1 (five source folds, seed 45, 100 maximum epochs, patience 30); select by lowest source-held-out segmentation loss. These selection-set scores are not independent internal test estimates.
3. Controlled D0–D3 (Fold 2, seed 45, 30 fixed epochs). The original split contains 1,078 training, 115 inner-validation and 385 outer evaluation images. D2 adds the auxiliary discrimination loss; all checkpoints are selected using inner-source segmentation loss. The catalogue is used for diagnostic evaluation, not parameter optimization or checkpoint selection.
4. Extended D1 (five source folds, fixed seed 45, 100 maximum epochs, patience 30). To compare with A0/A1, explicitly provide their run folders before executing D1:

```python
os.environ['BUS_A0_REFERENCE_RUN'] = '/path/to/A0/timestamped/run'
os.environ['BUS_A1_REFERENCE_RUN'] = '/path/to/A1/timestamped/run'
```

Without these variables, D1 still runs and exports its own metrics; reference comparisons are omitted. Do not compare single-fold pilot results with extended five-fold means as if the training protocols were identical.

## Portability changes and verification

- Personal Drive paths removed; optional mount and configurable repository/workspace paths added.
- Original research architecture, loss, optimization, training and evaluation code retained; only setup, input/output/cache paths, preliminary archive-path safety and optional reference-analysis wiring changed.
- Notebook outputs and transient metadata cleared. SHA-256 hashes record original and distributed notebook versions.
- All nine research notebooks were schema-validated and their Python code cells syntax-checked (excluding IPython shell/magic directives). The CPU real-image demonstration ran through D0, D1, D2, D3 and the A1-style variant with one epoch per model; D2 had eligible foreground/background cells and exercised its auxiliary loss.
- The eight-image CPU demonstration was executed; full BUS-BRA/BUSI training and GPU end-to-end reproduction were not performed as part of packaging. The demonstration outputs are not paper results. The included manifests are original experimental records; verify their redistribution permissions before making this repository public.

## Attribution and publication

Cite the original DSATNet, CMT-BUSNet, SAM, Swin Transformer V2, BUS-BRA and BUSI publications as appropriate. This repository bundles only the eight demo image/mask pairs, not full dataset archives or pretrained weights. The notebook and `demo/data/` include dataset citations, the BUS-BRA permission notice and original file hashes. If BUSI image redistribution permission is not confirmed, remove `demo/data/external/`, clear executed outputs, and use `DATA_SOURCE = "archives"` with both original ZIP archives obtained separately. The notebook contains no embedded image bytes. Changing the data source alone does not remove files from Git history. Third-party dependencies retain their own licenses. The project author should confirm code ownership and select a repository license before public redistribution; no license for the author's research code is assigned by this package. For course submission, share the actual repository URL with the instructor after reviewing contents and permissions.
