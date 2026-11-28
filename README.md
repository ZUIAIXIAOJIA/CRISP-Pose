# CRISP-Pose

### WiFi Knows What and When, Not How

Physics-guided recognize-then-generate for realistic 3D human motion from commodity WiFi.

[Project overview](#overview) · [Dataset](#dataset) · [Download](#download-and-release-status) · [Fixed splits](#evaluation-protocols) · [中文说明](README.zh-CN.md)

![Direct regression and the CRISP-Pose framework](docs/assets/overview.png)

## Overview

CRISP-Pose separates the motion cues available in WiFi channel state information (CSI) from the details supplied by a human motion prior. A recognizer estimates the action and facing direction, a signal-processing path extracts the motion rhythm, and a conditional diffusion model generates a skeleton sequence in the body frame. Parameter-free physics-consistency guidance encourages the generated whole-body speed to follow the measured energy fluctuations.

This repository is the public home for the CRISP-Pose dataset and its fixed evaluation protocols. Model training, inference, and evaluation code will be released upon paper acceptance.

## Dataset

The self-collected dataset contains **1,392 clips** of synchronized CSI and pose sequences.

| Property | Description |
|---|---|
| Participants | 5, identified as S01–S05 |
| Locations | 4, identified as A–D |
| Actions | 7 |
| Facing directions | Facing the camera (F), facing sideways (S) |
| Hardware | Intel WiFi Link 5300; 1 transmitter and 2 receivers, each with 3 antennas |
| Wireless band | 5 GHz |
| Packet rate | Approximately 600 Hz per transmitter–receiver link |
| Clip duration | Approximately 5–6 seconds |
| Pose annotations | 16 joints, extracted from synchronized monocular video using WHAM |
| Prepared sequence representation | 30 sampled pose slots per clip, with timestamps and validity masks |

The 30 pose slots are not the CSI packet rate. CSI is recorded at its packet timestamps; each sampled pose slot is associated with a local CSI time window.

| Action ID used in filenames | Description | Clips |
|---|---|---:|
| `pickup` | Picking up | 196 |
| `sit` | Sitting | 200 |
| `sitstand` | Sit-to-stand | 200 |
| `stand` | Standing | 200 |
| `step` | Stepping in place | 198 |
| `stretch` | Stretching | 199 |
| `wave` | Waving | 199 |
| **Total** | | **1,392** |

![Collection environment](docs/assets/collection.jpg)

The metadata and split files in this repository cover the 1,392 clips used in the paper. The study evaluates PerceptAlign Scene4 separately; third-party Scene4 recordings are not included in this release.

## Download and release status

| Resource | Status |
|---|---|
| Dataset description and clip metadata | Included in this repository |
| Fixed LOLO and LOSO split files | Included in this repository |
| CSI and pose dataset | [Download from Baidu Netdisk](https://pan.baidu.com/s/1L7YbatDlPH00cRYN1QSUkQ?pwd=5ax7), access code: **`5ax7`** |
| Training, inference, and evaluation code | To be released upon paper acceptance |
| Model checkpoints | Release details to be announced |

**Dataset download:** [Baidu Netdisk](https://pan.baidu.com/s/1L7YbatDlPH00cRYN1QSUkQ?pwd=5ax7) · **Access code: `5ax7`** · Shared folder: `mlposedata`.

Keep the downloaded directory structure intact. The shared collection retains 1,600 raw clips, including walk and clips outside the paper benchmark. The paper uses only the **1,392 clips** in `metadata/clips.json`. Full-frame pose annotations are provided for 1,598 raw clips, and the prepared `cache30/` representation covers the 1,392 benchmark clips. See `README_CRISP-Pose.md` and `DATA_FORMAT_CRISP-Pose.md` inside the download for file paths, synchronization, and scale conventions.

## Evaluation protocols

Use the supplied splits to reproduce the paper's partitioning.

- **LOLO, cross-location:** four folds. Each fold holds out one complete location.
- **LOSO, cross-user:** five folds. Each fold holds out one complete participant.
- Each JSON file contains disjoint `train`, `val`, and `test` lists of clip IDs. Fit normalization, model parameters, and other training statistics using `train` only; use `val` for selection.

| Protocol | Fold | Train | Validation | Test |
|---|---|---:|---:|---:|
| LOLO | A | 834 | 210 | 348 |
| LOLO | B | 835 | 210 | 347 |
| LOLO | C | 832 | 210 | 350 |
| LOLO | D | 835 | 210 | 347 |
| LOSO | S01 | 888 | 224 | 280 |
| LOSO | S02 | 889 | 224 | 279 |
| LOSO | S03 | 891 | 224 | 277 |
| LOSO | S04 | 888 | 224 | 280 |
| LOSO | S05 | 892 | 224 | 276 |

For cross-user evaluation, the held-out participant's pose annotations must not be used to estimate their bone-length condition; the paper uses the mean bone lengths of the training participants.

## Repository contents

```text
CRISP-Pose/
├── README.md
├── README.zh-CN.md
├── metadata/
│   ├── clips.json
│   ├── skeleton.json
│   └── dataset_summary.json
├── splits/
│   ├── lolo/lolo_{A,B,C,D}.json
│   └── loso/loso_{S01,S02,S03,S04,S05}.json
└── docs/
    ├── index.html
    ├── data-format.md
    └── assets/
```

See [data-format.md](docs/data-format.md) for clip identifiers, skeleton coordinates, timestamps, and validity masks.

## Paper and citation

**WiFi Knows What and When, Not How: Physics-Guided Recognize-then-Generate for Realistic 3D Human Motion**

Paper link and citation details will be added when available. This repository does not claim an acceptance or publication status.

## Questions

Please open a GitHub issue for questions about the dataset, file format, or fixed splits.
