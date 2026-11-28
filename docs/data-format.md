# Dataset format

This document describes the self-collected dataset used by CRISP-Pose. Download the shared `mlposedata` folder from [Baidu Netdisk](https://pan.baidu.com/s/1L7YbatDlPH00cRYN1QSUkQ?pwd=5ax7), using access code **`5ax7`**, and retain its directory structure.

## Download layout and benchmark scope

```text
mlposedata/
├── S01/ ... S05/csi/    Original Intel 5300 CSI recordings
├── poses16/            Full-frame, 16-joint pose sequences
├── cache30/            Prepared 30-slot benchmark representation
├── metadata/           Relative file paths, labels, synchronization, and scales
├── splits/             Four LOLO and five LOSO folds
├── masks/              Common valid-frame mask used in comparisons
├── README_CRISP-Pose.md
└── DATA_FORMAT_CRISP-Pose.md
```

The raw collection retains 1,600 clips, including walk and clips outside the paper benchmark. Full-frame poses are available for 1,598 of them. The paper uses only the 1,392 clips listed in `metadata/clips.json`; `cache30/` and all fixed splits cover this formal subset. The download's `metadata/clips_all.json` records the additional clips and marks benchmark membership.

## Clip identifiers

Example: `E1_pickup_S01_A_F_001`.

| Component | Meaning |
|---|---|
| `E1` | Collection environment identifier |
| `pickup` | Action name |
| `S01` | Participant identifier |
| `A` | Collection location |
| `F` | Facing label; F faces the camera and S faces sideways |
| `001` | Repetition identifier |

Use the metadata to interpret action names; some action names contain multiple words in their descriptions.

## Clip metadata and splits

The GitHub repository's `metadata/clips.json` contains the 1,392 formal clips, with `id`, `subject`, `action`, `position`, `orientation`, and `orientation_idx` fields. The download includes an extended version with relative paths to raw CSI, full-frame poses, and caches. Neither depends on the original computer's drive letters.

The split files provide `train`, `val`, and `test` clip IDs. Each location occurs in the test set of one LOLO fold; each participant occurs in the test set of one LOSO fold. Use the original IDs when joining CSI, skeletons, and split lists.

## Prepared pose and rhythm cache

The existing prepared representation uses one `.npz` file per clip. The following fields are the core fields in that representation.

| Field | Shape | Meaning |
|---|---|---|
| `pose` | `(30, 16, 3)` | Skeleton coordinates in metres, relative to the pelvis |
| `pts_s` | `(30,)` | Sampled pose timestamps in seconds |
| `frame_indices` | `(30,)` | Indices into the full-frame pose sequence, usable on real valid slots |
| `joint_mask` | `(30, 16)` | Joint validity |
| `valid_frames_mask` | `(30,)` | Frame validity |
| `real_slot_mask` | `(30,)` | Whether a time slot corresponds to an actual sampled observation |
| `cond_Y` | `(30, 18)` | Prepared rhythm condition |
| `valid_Y` | `(30,)` | Validity of the rhythm condition |
| `Y_channel_mask` | `(30, 18)` | Per-channel validity |
| `subject`, `position`, `orientation_name` | Scalars | Clip labels |

The coordinate axes follow the source camera convention, with x right, y down, and z forward. Dataset-specific gravity and the skeleton edges are provided in `metadata/skeleton.json`. Body-frame canonicalization is a model preprocessing step, not an intrinsic change to the stored camera-frame skeleton.

Pose validity combines joint and frame validity with `real_slot_mask`. Adjacent-slot motion measurements require both endpoints to be valid and must use the actual timestamp difference. Raw CSI packet timestamps and sampled pose timestamps serve different purposes; match them by time, not by assuming one CSI packet per skeleton frame.

## Full-frame poses and synchronization

Files in `poses16/` contain `pose_3d` with shape `(F, 16, 3)`, video timestamps `pts_s` with shape `(F,)`, frame identifiers, joint validity, and frame validity. `F` is the number of frames in the source video. Pose coordinates are in metres and already include the frozen subject-scale coefficient used by the paper. **Do not apply that coefficient a second time.** Both these full-frame poses and the cached 30-slot poses use the same scale.

The raw `.dat` files use the Intel 5300 CSI Tool binary format. The formal clips' two receiver-specific synchronization offsets are provided in the download's `metadata/sync_offsets.json`. Unwrap the CSI `timestamp_low` clock, convert microseconds to seconds, and measure elapsed time from the recording's first CSI packet. The synchronization convention is:

```text
t_video = t_CSI_elapsed + delta_s
```

RX1 and RX2 use their own offsets. Extra clips outside the benchmark may not have formal synchronization offsets; consult their metadata instead of assuming an offset. See `DATA_FORMAT_CRISP-Pose.md` inside the download for the full field definitions.

## Joint order

0. Pelvis
1. RHip
2. RKnee
3. RAnkle
4. LHip
5. LKnee
6. LAnkle
7. Spine
8. Thorax
9. Nose
10. LShoulder
11. LElbow
12. LWrist
13. RShoulder
14. RElbow
15. RWrist

## Evaluation

The paper reports PA-MPJPE, pelvis-centred MPJPE without rotation or scale alignment, PCK after Procrustes alignment, skill scores, and a temporal amplitude ratio. Comparative experiments use frames valid for all compared methods. Ablations use all valid frames. The evaluation implementation will be released with the code upon acceptance.
