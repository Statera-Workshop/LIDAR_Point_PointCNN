# LIDAR_Point_PointCNN

**PAI-SG Phase 11 `PointCNN` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PointCNN | `perception.observed_attribute` | supervised | from_scratch, S budget | pass | 0.877 | 5 / 5 |

## Method

Learned X-transformation of each neighbourhood before the convolution.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Li et al., PointCNN: Convolution on X-transformed points, NeurIPS 2018

## Results

Data: KITTI Object, first 3,000 training frames: 512-point object crops (Car, Pedestrian, Cyclist, background box); every 5th frame is test.

Value: class-balanced accuracy over 4 classes (chance 0.25; minimum 0.35).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `li_pointcnn` | 0.877 | 0.250 | 0.350 | 0.646 -> 0.414 | pass |
| 778 | `li_pointcnn_s778` | 0.886 | 0.250 | 0.350 | 0.661 -> 0.416 | pass |
| 779 | `li_pointcnn_s779` | 0.896 | 0.250 | 0.350 | 0.660 -> 0.415 | pass |
| 780 | `li_pointcnn_s780` | 0.897 | 0.250 | 0.350 | 0.666 -> 0.414 | pass |
| 781 | `li_pointcnn_s781` | 0.883 | 0.250 | 0.350 | 0.658 -> 0.412 | pass |

All 5 finished seeds: mean 0.888, range 0.877 - 0.897 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 4434676 |
| n_train | 10714 |
| n_test | 2765 |
| frames | 3000 |
| class_counts | [8685, 1539, 508, 2747] |
| confusion | [[1600, 14, 34, 116], [3, 300, 16, 10], [3, 20, 95, 5], [23, 18, 4, 504]] |
| train_min | 2.7 |
| peak_vram_gb | 0.54 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `li_pointcnn_model.pth` (17.8 MB), SHA-256 `f1b43afeea0244a051b8cd3fdb71ffd3f1bfdedb6b06b3a8d6f63cf0aef89147`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_lidar.py --model pointcnn --name li_pointcnn
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
