<div align="center">

# 🚀 YOLOv8 — Object Detection, Segmentation & Classification

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-8.0.5-orange)](https://github.com/ultralytics/ultralytics)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)](#installation)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

## 📖 Overview

This repository is a personal study and practice copy of **Ultralytics YOLOv8** (source version
`8.0.5`). YOLOv8 is a state-of-the-art, anchor-free YOLO model for **object detection**, **instance
segmentation**, and **image classification**. It provides a unified Python API and CLI for training,
validation, prediction, and export.

> ℹ️ **Source & attribution:** The code in this repository is replicated from the official
> [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) project, which is distributed under
> the **GPL-3.0** license. It is kept here for personal learning and research only. Credit for the
> original implementation belongs to Ultralytics and its contributors. See
> [Acknowledgements](#-acknowledgements).

## ✨ Features

- 🎯 **Object Detection** — detect objects with bounding boxes.
- 🧩 **Instance Segmentation** — predict per-instance masks.
- 🏷️ **Image Classification** — classify images into categories.
- ⚡ **Unified CLI & Python API** — one `yolo` command for every task.
- 🔁 **Train / Val / Predict / Export** — full workflow in one codebase.

## 📦 Supported Tasks

| Task | Module | Example weight |
|------|--------|----------------|
| Detection | `ultralytics/yolo/v8/detect` | `yolov8n.pt` |
| Segmentation | `ultralytics/yolo/v8/segment` | `yolov8n-seg.pt` |
| Classification | `ultralytics/yolo/v8/classify` | `yolov8n-cls.pt` |

## 🛠️ Installation

```bash
# From source
pip install -r requirements.txt
pip install -e .
```

Requirements: Python >= 3.7 and PyTorch >= 1.7 (see `requirements.txt`).

## 🚀 Quick Start

### Python API

```python
from ultralytics import YOLO

# Load a pretrained model (downloads automatically on first use)
model = YOLO("yolov8n.pt")

# Predict on an image, a video, or a webcam (source=0)
results = model("bus.jpg")
results = model(source=0, show=True)
```

### CLI

```bash
# Detection
yolo task=detect mode=predict model=yolov8n.pt source=bus.jpg

# Segmentation
yolo task=segment mode=predict model=yolov8n-seg.pt source=0 show=True

# Classification
yolo task=classify mode=predict model=yolov8n-cls.pt source=bus.jpg

# Training
yolo task=detect mode=train model=yolov8n.pt data=coco128.yaml epochs=3 imgsz=640
```

## 📁 Project Structure

```text
.
├── ultralytics/          # Core package: models, data, engine, CLI, HUB
│   └── yolo/v8/          # detect / segment / classify tasks
├── docs/                 # Documentation sources
├── examples/             # Tutorial notebook
├── tests/                # Tests
├── docker/               # Dockerfiles
├── requirements.txt      # Dependencies
├── setup.py              # Packaging
└── README.md             # This file
```

## 🙏 Acknowledgements

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) — the original project this code
  is replicated from, licensed under GPL-3.0. All credit for the implementation goes to Ultralytics
  and the open-source community.
- The YOLO series authors and the wider computer-vision community.

## 📄 License

The documentation and repository materials in this project are released under the **MIT License**.

© skywalkerqqq

> Note: the replicated source code originates from Ultralytics YOLOv8 (GPL-3.0). Please respect the
> original license when using the upstream code.

## 👥 Contributors

- [skywalkerqqq](https://github.com/skywalkerqqq)
