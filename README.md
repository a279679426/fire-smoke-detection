# 火焰与烟雾检测实验

**简体中文** · [English](README.en.md) · [项目详情](https://a279679426.github.io/fire-smoke-detection.html)

## 怎么从三组 YOLO11 日志读出火焰和烟雾检测指标？

查看三组 YOLO11 火焰、烟雾及其他目标的检测记录。用两个验证指标比较不同实验，再用自己的数据测试训练入口。

## 验证集结果

每组取最后一轮。点击实验名查看逐轮记录。

| 运行 | 轮次 | mAP50 | mAP50–95 |
|---|---:|---:|---:|
| [exp](results/exp/results.csv) | 23 | 36.69% | 18.18% |
| [exp3](results/exp3/results.csv) | 20 | 40.03% | 19.94% |
| [exp33](results/exp33/results.csv) | 2 | 4.86% | 1.49% |

## 快速开始

历史结果可以直接阅读。训练前按 `dataset.yaml` 准备 YOLO 标签和对应图片。

```sh
python train.py --check
python -m pip install -r requirements.txt
python train.py --epochs 1 --batch 2
```

在 `dataset/images` 和 `dataset/labels` 下分别建立 train 与 val。先检查目录，再试跑一轮。用 `--data` 指定其他数据根目录。

## 使用说明

核对 3 组 CSV 的轮次及两项指标，验证目录检查。未重新训练。

未附原始图片和模型权重。表格记录的是历史验证集结果，不能据此用于现场火灾报警。

## 相关文件

[train.py](train.py) · [dataset.yaml](dataset.yaml) · [summary.md](summary.md) · [组件与许可](NOTICE.md)
