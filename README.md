# 烟火识别实验 / fire-smoke-detection

简体中文 · [English](README.en.md)

**保留 YOLO11 检测火焰和烟雾的训练入口、配置和结果记录。**

YOLO11 experimental training logs for fire and smoke detection.

适用于阅读实验日志和对照训练参数。

## 项目入口

[train.py](train.py)

## 当前范围

实验记录，需自行配置数据集和环境。

---

<!-- catalog-intro-end -->
## Fire & Smoke Detection · 烟火识别

整理火焰、烟雾和其他目标的 YOLO11 实验日志，附数据目录检查和训练入口。

Study YOLO11 training logs for fire, smoke and other objects.

exp3 的 20 轮记录最后一行验证集 mAP50 为 **40.03%**，mAP50–95 为 **19.94%**。另有两份短跑日志。
[各组实验结果和原始 CSV](summary.md) · [类别顺序](dataset.yaml)

## 准备自己的数据

按 dataset.yaml 类别顺序提供 YOLO 格式标注。数据放在 dataset/images/train、dataset/images/val 两个目录，标签对应 dataset/labels/train 和 dataset/labels/val。每张图片和标签使用相同的文件名主干。训练入口不附原始图片、预训练权重或上游整套源码。

```sh
python train.py --check
python -m pip install -r requirements.txt
python train.py --epochs 1 --batch 2
```

第一步只检查目录存在性，最后一步执行一次短训练。通过 `--data` 指定其他数据根目录。可移植的入口使用 yolo11n.yaml，历史模型与本机硬件配置不完整，无法保证重现实验数值。见 [来源与授权](NOTICE.md)。
