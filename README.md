# 🪂 Advanced AI-Powered Fall Detection & Protection System

![Status](https://img.shields.io/badge/Status-Prototyped_%26_Patented-success)
![Domain](https://img.shields.io/badge/Domain-Computer_Vision_%7C_Edge_AI_%7C_Hardware_Integration-blue)
![Model](https://img.shields.io/badge/Model-YOLOv10-orange)

## 📌 Project Overview

This repository outlines the system architecture and patented hardware design of an advanced, AI-driven fall protection system. Designed to prevent fatal injuries in high-risk environments such as construction sites and high-rise balconies, this system represents a complete end-to-end engineering pipeline—bridging cutting-edge computer vision with ultra-fast mechanical actuation.

The core of the system relies on a **YOLO-based deep learning algorithm** deployed at the edge to detect human figures in free-fall. Upon positive classification, the system triggers a chemical airbag mechanism, deploying a high-strength protective net in under two seconds.

### 📜 Patent Information
*   **Design Registration Number:** `435881-001`
*   **Inventors:** Vellore Institute of Technology, Dr. Sujatha Rajkumar, Harshit Poddar, Vansh Jain, Parshwanath V Jain.
*   *Note: Please refer to `docs/image_3b061f.jpg` to view the official Design Registration Certificate.*

---

## 🧠 My Contribution: The Machine Learning Pipeline

As a core technical contributor, my primary focus was designing, testing, and optimizing the **YOLO object detection pipeline**. 

Building an ML model for a physical, life-saving device requires moving beyond standard metrics (like mAP) and optimizing for strict, real-world physical constraints. The machine learning architecture was built to solve the following engineering challenges:

*   **Real-Time Latency Constraints (The 1-2 Second Window):** The entire system loop—from the camera capturing the frame, to model inference, to the physical deployment of the net—operates under a strict target response time of 1-2 seconds. Any latency in the vision pipeline could result in a system failure.
*   **Edge-Optimized Model Selection:** Implementing **YOLOv10** to achieve high-precision detection of human figures in dynamic motion (free-fall). The model architecture was selected specifically to maintain high inference speeds suitable for resource-constrained edge devices without sacrificing recall.
*   **Hardware Integration & Signal Actuation:** Ensuring the software inference layer flawlessly handshakes with the hardware layer, converting a positive bounding-box classification into a reliable electrical trigger for the airbag combustion mechanism.

---

## ⚙️ System Architecture

The project is divided into three interconnected subsystems: Vision, Actuation, and Telemetry.

### 1. Vision & Detection Subsystem
*   **Optical Input:** An array of 360-degree cameras is strategically installed beneath balconies and high-risk zones, providing continuous, overlapping coverage of the designated fall areas.
*   **Real-Time Inference Engine:** A pre-trained YOLO algorithm processes the live video feeds. The model is fine-tuned to distinguish between a falling human and static environmental anomalies (e.g., falling debris, birds, or shadows), minimizing false positives that would lead to costly accidental deployments.

### 2. Rapid Hardware Actuation Subsystem
*   **Chemical Deployment:** Once a fall event passes the confidence threshold, an electronic trigger fires an airbag mechanism. This airbag contains a specialized chemical compound that combusts and expands almost instantaneously.
*   **Structural Support:** The explosive force propels two retractable rods made of high-strength carbon fiber. Engineered with carbon fiber hinges, these rods shoot outward to provide the structural skeleton for the net.
*   **Catch Mechanism:** A Kevlar net (available in configurations up to 10x12 meters) is deployed. The net features a medium-to-large mesh design and specific knotting patterns (like the kite door knot) to balance necessary aerodynamic airflow with extreme tensile strength and heat resistance.

### 3. State Monitoring & Telemetry
*   **Central Dashboard:** A custom-built database and User Interface (UI) track the telemetry and functional status of the system across every floor of a building.
*   **Logging Metrics:** The system continuously logs operational readiness, including sensor health, "Net Status" (Open/Closed), and event logs ("Fall Detected: Yes/No"), ensuring maintenance teams can easily audit the hardware.

---

## 🚀 Future Scope & Optimization

While the physical design is finalized and patented, the machine learning and software architectures are undergoing continuous iterative improvements:

*   **Native Edge AI Processing:** Migrating the YOLO inference directly onto the camera's internal hardware (Edge TPUs/NPUs) to eliminate network transmission latency and further reduce decision-making time.
*   **Multimodal Sensor Fusion:** Integrating the YOLO optical data with LiDAR or infrared (IR) depth sensors. This fusion will significantly improve the model's spatial awareness, eliminate optical false positives, and ensure the system remains fully operational in harsh weather conditions or low-light environments.
