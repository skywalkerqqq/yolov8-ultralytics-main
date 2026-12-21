<div align="center">

# 🚀 YOLOv8 — 目标检测、实例分割与图像分类

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-8.0.5-orange)](https://github.com/ultralytics/ultralytics)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)](#installation)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

## 📖 简介

本仓库是 **Ultralytics YOLOv8**（源码版本 `8.0.5`）的个人学习与练习副本。YOLOv8 是一个先进的、无锚框（anchor-free）的 YOLO 模型，支持**目标检测**、**实例分割**与**图像分类**，并提供统一的 Python API 与 CLI，用于训练、验证、预测和导出。

> ℹ️ **来源与署名：** 本仓库代码复刻自官方 [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) 项目，原项目采用 **GPL-3.0** 许可证。此处仅用于个人学习与研究。原始实现的著作权归 Ultralytics 及其贡献者所有，详见[致谢](#-致谢)。

## ✨ 特性

- 🎯 **目标检测** —— 使用边界框检测目标。
- 🧩 **实例分割** —— 预测每个实例的掩码。
- 🏷️ **图像分类** —— 将图像分类到不同类别。
- ⚡ **统一的 CLI 与 Python API** —— 一条 `yolo` 命令完成所有任务。
- 🔁 **训练 / 验证 / 预测 / 导出** —— 一套代码完成完整流程。

## 📦 支持的任务

| 任务 | 模块 | 示例权重 |
|------|------|----------|
| 目标检测 | `ultralytics/yolo/v8/detect` | `yolov8n.pt` |
| 实例分割 | `ultralytics/yolo/v8/segment` | `yolov8n-seg.pt` |
| 图像分类 | `ultralytics/yolo/v8/classify` | `yolov8n-cls.pt` |

## 🛠️ 安装

```bash
# 从源码安装
pip install -r requirements.txt
pip install -e .
```

环境要求：Python >= 3.7，PyTorch >= 1.7（见 `requirements.txt`）。

## 🚀 快速开始

### Python API

```python
from ultralytics import YOLO

# 加载预训练模型（首次使用会自动下载）
model = YOLO("yolov8n.pt")

# 对图像、视频或摄像头（source=0）进行预测
results = model("bus.jpg")
results = model(source=0, show=True)
```

### CLI

```bash
# 目标检测
yolo task=detect mode=predict model=yolov8n.pt source=bus.jpg

# 实例分割
yolo task=segment mode=predict model=yolov8n-seg.pt source=0 show=True

# 图像分类
yolo task=classify mode=predict model=yolov8n-cls.pt source=bus.jpg

# 训练
yolo task=detect mode=train model=yolov8n.pt data=coco128.yaml epochs=3 imgsz=640
```

## 📁 项目结构

```text
.
├── ultralytics/          # 核心包：模型、数据、引擎、CLI、HUB
│   └── yolo/v8/          # detect / segment / classify 三个任务
├── docs/                 # 文档源文件
├── examples/             # 教程 notebook
├── tests/                # 测试
├── docker/               # Dockerfile
├── requirements.txt      # 依赖
├── setup.py              # 打包配置
└── README.md             # 本文件
```

## 🙏 致谢

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) —— 本代码复刻自的原始项目，采用 GPL-3.0 许可证。实现的所有功劳归 Ultralytics 及开源社区所有。
- YOLO 系列作者及更广泛的计算机视觉社区。

## 📄 许可证

本项目的文档与仓库材料采用 **MIT 许可证** 发布。

© skywalkerqqq

> 注：复刻的源代码源自 Ultralytics YOLOv8（GPL-3.0）。使用上游代码时请遵守其原始许可证。

## 👥 贡献者

- [skywalkerqqq](https://github.com/skywalkerqqq)
