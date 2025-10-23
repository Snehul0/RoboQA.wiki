<p align="center">
  <img src="https://raw.githubusercontent.com/XinxinTaiCoder/RoboQA/main/RoboQA%20Logo%2020251023.png" alt="RoboQA Logo" width="220"/>
</p>

<h1 align="center">RoboQA Wiki</h1>
<p align="center">
  Data Quality Assurance Framework for Autonomous Driving Datasets
</p>

---

## 📘 About RoboQA

**RoboQA** (Robotics Quality Assurance) is an open-source **ROS2 framework** designed to automatically detect:
- Temporal desynchronization across LiDAR, camera, radar, and IMU sensors  
- Missing or corrupted sensor data  
- Drift or degradation in data collection pipelines  

It acts as a **QA layer** between data acquisition and model training — catching dataset issues early to prevent costly training errors and misaligned perception models.

---

## 🧭 Table of Contents

- [Getting Started](./Getting-Started)
- [System Architecture](./System-Architecture)
- [Temporal QA Module](./Temporal-QA-Module)
- [Data Anomaly Detection](./Data-Anomaly-Detection)
- [Visualization & Reporting](./Visualization-and-Reporting)
- [Development Guide](./Development-Guide)
- [FAQ](./FAQ)

---

## ⚙️ Key Components

| Component | Description |
|------------|-------------|
| **Temporal QA** | Checks time alignment between LiDAR, camera, radar, and IMU |
| **Anomaly Detector** | Identifies missing frames, corrupted files, and degraded signals |
| **Visualizer** | Generates synchronization and anomaly reports |
| **ROS2 Bridge** | Integrates with existing data collection pipelines |

---

## 🚀 Quick Start

1. Clone the main repository:
   ```bash
   git clone https://github.com/XinxinTaiCoder/RoboQA.git
<img width="1536" height="1024" alt="RoboQA Logo 20251023" src="https://github.com/user-attachments/assets/d901dde2-bf06-45ec-b32f-e53a7dc4113b" />
