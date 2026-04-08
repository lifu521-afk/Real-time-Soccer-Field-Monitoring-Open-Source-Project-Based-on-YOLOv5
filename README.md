# Football Field Real-Time Monitoring Project (YOLOv5 Open-Source Reference)

> A YOLOv5-based football field real-time monitoring open-source project for GitHub sharing, learning, reproduction, and secondary development.

[Chinese Version](./README.zh-CN.md)

## Project Overview

### What this project does

This project is a GitHub-shared reference implementation for football field real-time monitoring. It detects and localizes key targets such as players, footballs, referees, and goals with bounding boxes, and outputs results ready for reproduction and deployment.

### Why this project is useful

- Provides a reproducible end-to-end pipeline for training, validation, and inference
- Helps iterate experiments quickly and improve detection accuracy and stability
- Supports real-time football video monitoring, event statistics, and post-match analysis

### Model used

This project is based on the **YOLOv5** object detection model. It can be fine-tuned from the pretrained `yolov5s.pt` weights, and uses `best.pt` for validation and inference.

## Highlights

- Keeps the core detection workflow: `train.py` / `val.py` / `detect.py`
- Uses a streamlined project structure with non-core modules removed
- Provides reproducible commands for environment setup and full workflow execution

## Quick Navigation

- Dataset config: `dataset/data.yaml`
- Training config: `data/`, `models/`
- Utility modules: `utils/`
- Upload checklist: `GITHUB_UPLOAD_CHECKLIST.md`

## Quick Start

```bash
pip install -r requirements.txt
python train.py --data dataset/data.yaml --img 640 --batch 16 --epochs 100 --weights yolov5s.pt
python val.py --data dataset/data.yaml --weights runs/train/exp/weights/best.pt
python detect.py --weights runs/train/exp/weights/best.pt --source <image_or_video_path>
```

## Results (Placeholder)

| Item | Value |
|---|---|
| Best model | `runs/train/exp/weights/best.pt` |
| Validation metrics | mAP@0.5: `TBD` / mAP@0.5:0.95: `TBD` |
| Visualization | `assets/results/example1.jpg` (placeholder) |

## Project Structure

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

## Upload Recommendations

- Review before commit: `GITHUB_UPLOAD_CHECKLIST.md`
- Avoid committing: raw `dataset/` files, `runs/` artifacts, archives, and local caches
- Recommended to commit: source code, configs, key experiment settings, and reproducible commands
