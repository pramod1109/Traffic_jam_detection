# 🚦 Traffic Jam Detection using YOLOv8

This project detects **traffic congestion in real-time or video input** using computer vision. It leverages **Ultralytics YOLOv8** for vehicle detection and applies motion + density-based logic to determine traffic conditions.

---

## 🧠 Problem Statement

Given a traffic video (CCTV-style), the system should:
- Detect vehicles (cars, buses, trucks, bikes)
- Analyze movement and density
- Classify traffic state as:
  - 🟢 Normal Traffic
  - 🚨 Traffic Jam

---

## ⚙️ Tech Stack

- Python 🐍
- OpenCV 📷
- Matplotlib 📊
- Ultralytics YOLOv8 🤖

---

## 📦 Installation

```bash
pip install ultralytics opencv-python matplotlib numpy
