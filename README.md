# Dynamic Object Detection for Smart Farming Using Drone Technology

**B.Tech Major Project · Vel Tech Rangarajan Dr. Sagunthala R&D Institute of Science and Technology, Chennai, India**  
Supervisor: Dr. D. Umanandhini &nbsp;·&nbsp; Published: AIP Conference Proceedings (Scopus-indexed)

📄 **Publication:** Gunnala, R., Umanandhini, D., & Gunnala, V. (2026). Dynamic Object Detection for Smart Farming Using Drone Technology. AIP Conference Proceedings, 3345(1), 020190. ICRTACES 2024.  
🔗 **DOI:** [https://doi.org/10.1063/5.0298501](https://doi.org/10.1063/5.0298501)

---

## Overview

A real-time crop disease detection system combining drone technology and the YOLOv5 object detection algorithm to provide instant, actionable insights into field conditions — enabling farmers to monitor crops, identify diseases, detect pests, and assess environmental conditions without manual field inspections.

---

## Results

| Metric | Our System | Prior Methods |
|---|---|---|
| Mean Average Precision (mAP) | 78.5% | ~65.3% |
| F1-Score | 0.82 | ~0.70 |
| True Positive Rate | 92% | — |
| False Positive Rate | 4% | — |
| Avg. Processing Time | 0.5s/image | — |
| End-to-End Latency | 1.2 seconds | — |

---

## System Architecture

```
Drone (Camera + Pixhawk Autopilot)
        ↓
Image Capture (High-Resolution, Aerial)
        ↓
Raspberry Pi Controller
        ↓
Image Preprocessing (Resize, Normalize, Augment)
        ↓
YOLOv5 Object Detection Model
        ↓
Disease Classification & Confidence Scoring
        ↓
Flask API → Ground Station UI (Alerts & Recommendations)
```

---

## Methodology

### Hardware

- **Drone Platform** — Equipped with high-resolution camera and Pixhawk autopilot for autonomous GPS-guided flight
- **Raspberry Pi** — Central processing unit for real-time inference
- **Camera Module** — Aerial imagery at regular intervals along predefined flight paths

### Algorithm

- **YOLOv5 (You Only Look Once)** — Real-time object detection, chosen for its balance of speed and accuracy in dynamic agricultural environments
- **OpenCV** — Image preprocessing, frame capture, and annotation
- **Flask API** — Lightweight backend serving detection results to the ground station

### Training Pipeline

1. Dataset collection: Drone-captured images of crops, pests, and field conditions
2. Preprocessing: Resizing, normalization, data augmentation
3. Model training with YOLOv5 on labeled agricultural dataset
4. Validation using mAP and F1-score
5. Deployment on Raspberry Pi for edge inference

### Key Research Contribution

Investigated the transfer gap between general-purpose object detection models (trained on COCO-style datasets) and domain-specific agricultural imagery — identifying spatial resolution mismatch and spectral domain differences as primary failure modes. Domain-adapted models outperformed off-the-shelf alternatives significantly.

---

## Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)

- **Detection:** YOLOv5, OpenCV
- **Deep Learning:** PyTorch, TensorFlow/Keras
- **Backend:** Flask
- **Hardware:** Raspberry Pi, Pixhawk Autopilot
- **OS:** Ubuntu Linux

---

## Publication

This work was presented at the International Conference on Recent Trends in Artificial Intelligence, Cyber Security, and Embedded Systems (ICRTACES 2024) and published in AIP Conference Proceedings (Scopus-indexed).

```
Gunnala, R., Umanandhini, D., & Gunnala, V. (2026).
Dynamic Object Detection for Smart Farming Using Drone Technology.
AIP Conference Proceedings, 3345(1), 020190.
https://doi.org/10.1063/5.0298501
```

---

## Authors

| Name | Role | Institution |
|---|---|---|
| Gunnala Rakesh | First Author | Vel Tech University |
| Dr. D. Umanandhini | Supervisor | Vel Tech University |
| Gunnala Vignesh | Co-Author | Vel Tech University |

---

**Vignesh Gunnala**  
📧 vigneshgunnala440@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/vignesh-gunnala-5547711b4/) · [Portfolio](https://vigneshgunnalaportfolio.netlify.app/)
