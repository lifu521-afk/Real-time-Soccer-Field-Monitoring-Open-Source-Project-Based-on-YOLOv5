# 足球赛场实时监测项目（YOLOv5 开源参考版）

> 基于 YOLOv5 的足球赛场实时监测开源项目：用于上传 GitHub，供他人学习、复现与二次开发。

[中文说明](./README.zh-CN.md)

## 项目简介

### 这个项目是做什么的

本项目是面向 GitHub 共享的足球赛场实时监测参考实现，核心目标是实时识别球员、足球、裁判、球门等目标并定位其边界框，输出可用于复现与部署的检测结果。

### 这个项目有什么作用

- 为开发者提供一套可复现的训练、验证、推理流程
- 帮助快速迭代实验，提升检测精度与稳定性
- 支持将训练后的模型用于足球视频实时监测、事件统计与赛后分析

### 使用的模型

本项目基于 **YOLOv5** 目标检测模型，默认可从 `yolov5s.pt` 预训练权重开始微调训练；训练完成后使用 `best.pt` 进行验证和推理。

## 项目亮点

- 保留检测主链路：`train.py` / `val.py` / `detect.py`
- 项目结构精简：去除分类、分割、云部署与 CI 非核心模块
- 易复现：提供完整环境安装与训练验证推理命令

## 首页导航

- 数据配置：`dataset/data.yaml`
- 训练配置：`data/`、`models/`
- 公共工具：`utils/`
- 上传检查：`GITHUB_UPLOAD_CHECKLIST.md`

## 快速复现

```bash
pip install -r requirements.txt
python train.py --data dataset/data.yaml --img 640 --batch 16 --epochs 100 --weights yolov5s.pt
python val.py --data dataset/data.yaml --weights runs/train/exp/weights/best.pt
python detect.py --weights runs/train/exp/weights/best.pt --source <image_or_video_path>
```

## 结果展示（占位）


| 项目 | 内容 |
|---|---|
| 最佳模型 | `runs/train/exp/weights/best.pt` |
| 验证指标 | mAP@0.5: `待填写` / mAP@0.5:0.95: `待填写` |
| 可视化结果 | `assets/results/example1.jpg`（占位） |

## 项目结构

```text
.
├── train.py
├── val.py
├── detect.py
├── dataset/
│   └── data.yaml
├── data/
├── models/
├── utils/
├── requirements.txt
├── pyproject.toml
└── GITHUB_UPLOAD_CHECKLIST.md
```


- 提交前先检查：`GITHUB_UPLOAD_CHECKLIST.md`
- 不建议提交：`dataset/` 原始数据、`runs/` 训练产物、压缩包与本地缓存
- 建议提交：源码、配置、关键实验参数、可复现实验命令
