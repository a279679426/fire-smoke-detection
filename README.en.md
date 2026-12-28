# Fire and Smoke Detection

[简体中文](README.md) · **English** · [Project details](https://a279679426.github.io/en/fire-smoke-detection.html)

## How do I read validation metrics from three YOLO11 fire and smoke runs?

Inspect three YOLO11 runs covering fire, smoke and other objects. Compare two validation metrics and try the training entry point on your own dataset.

## Validation results

Each row shows the final epoch. Select a run to inspect its full history.

| Run | Epochs | mAP50 | mAP50–95 |
|---|---:|---:|---:|
| [exp](results/exp/results.csv) | 23 | 36.69% | 18.18% |
| [exp3](results/exp3/results.csv) | 20 | 40.03% | 19.94% |
| [exp33](results/exp33/results.csv) | 2 | 4.86% | 1.49% |

## Quick start

The logged results are ready to inspect. For training, prepare paired images and YOLO labels using the class order in `dataset.yaml`.

```sh
python train.py --check
python -m pip install -r requirements.txt
python train.py --epochs 1 --batch 2
```

Create train and val splits under both `dataset/images` and `dataset/labels`. Check directories before the one-epoch run. Use `--data` for another dataset root.

## Usage notes

Checked epoch counts and two metrics in three CSV files. No retraining.

Original images and model weights are absent. The table reports historical validation results. This experiment is unsuitable for operational fire alarms.

## Files and resources

[train.py](train.py) · [dataset.yaml](dataset.yaml) · [summary.md](summary.md) · [Notices](NOTICE.md)
