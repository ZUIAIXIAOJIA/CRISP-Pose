# Dataset format

This document describes the prepared self-collected dataset used by CRISP-Pose. Data archive download instructions will be added before the archive release.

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

`metadata/clips.json` contains the 1,392 formal clips, with `id`, `subject`, `action`, `position`, `orientation`, and `orientation_idx` fields. It contains no local recording paths.

The split files provide `train`, `val`, and `test` clip IDs. Each location occurs in the test set of one LOLO fold; each participant occurs in the test set of one LOSO fold. Use the original IDs when joining CSI, skeletons, and split lists.

## Prepared pose and rhythm cache

The existing prepared representation uses one `.npz` file per clip. The following fields are the core fields in that representation.

| Field | Shape | Meaning |
|---|---|---|
| `pose` | `(30, 16, 3)` | Skeleton coordinates in metres, relative to the pelvis |
| `pts_s` | `(30,)` | Sampled pose timestamps in seconds |
| `frame_indices` | `(30,)` | Associated video frame indices |
| `joint_mask` | `(30, 16)` | Joint validity |
| `valid_frames_mask` | `(30,)` | Frame validity |
| `real_slot_mask` | `(30,)` | Whether a time slot corresponds to an actual sampled observation |
| `cond_Y` | `(30, 18)` | Prepared rhythm condition |
| `valid_Y` | `(30,)` | Validity of the rhythm condition |
| `Y_channel_mask` | `(30, 18)` | Per-channel validity |
| `subject`, `position`, `orientation_name` | Scalars | Clip labels |

The coordinate axes follow the source camera convention, with x right, y down, and z forward. Dataset-specific gravity and the skeleton edges are provided in `metadata/skeleton.json`. Body-frame canonicalization is a model preprocessing step, not an intrinsic change to the stored camera-frame skeleton.

Pose validity combines joint and frame validity with `real_slot_mask`. Adjacent-slot motion measurements require both endpoints to be valid and must use the actual timestamp difference. Raw CSI packet timestamps and sampled pose timestamps serve different purposes; match them by time, not by assuming one CSI packet per skeleton frame.

The archive layout, raw CSI field specification, and extraction commands will be documented with the downloadable archives. The prepared cache description does not imply that raw CSI has already been uploaded.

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
