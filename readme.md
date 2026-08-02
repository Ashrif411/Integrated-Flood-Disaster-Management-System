# An Integrated Flood Disaster Management System for Flood Damage Segmentation, Quantification and Victim Detection Using a Heterogeneous Vision-based Framework

**Paper:** *Under Review*    
**License:** *TBD*  
**DOI:** *TBD*

**Authors:**  
Md. Ashrif Rahman Arian, Md. Mehedi Hasan Shishir, Sadman Islam Chowdhury Samin, Rifah Anjum, Shahnewaz Siddique

**Affiliation:**  
Department of Electrical and Computer Engineering, North South University, Dhaka 1229, Bangladesh. :contentReference[oaicite:0]{index=0}

---

# Publication Status

**Under Review**

---

# Abstract

This repository accompanies our research on an integrated flood disaster management framework that combines satellite-based flood segmentation, economic damage quantification, and UAV-based flood victim detection. The framework employs SegFormer-B3 for semantic segmentation of pre- and post-flood satellite imagery to estimate flood-induced economic damage and RT-DETR for real-time victim detection from UAV images. By integrating these components, the system guides UAV deployment using satellite-derived flood maps, enabling faster and more efficient disaster response and supporting data-driven decision making. :contentReference[oaicite:1]{index=1}

---

# Framework Overview

![Framework](assets/framework-overview.png)


Pre-flood & Post-flood Satellite Images
                │
                ▼
        SegFormer-B3
                │
                ▼
   Flood Segmentation Maps
                │
      ┌─────────┴─────────┐
      ▼                   ▼
Economic Damage      Flood Extent Map
 Quantification             │
                            ▼
                  UAV Flight Planning
                            │
                            ▼
                    UAV Image Capture
                            │
                            ▼
                        RT-DETR
                            │
                            ▼
                 Flood Victim Detection



---

# Key Contributions

1. Developed a transformer-based flood segmentation framework using **SegFormer-B3** for accurate land-cover segmentation from pre- and post-flood satellite imagery.
2. Proposed an economic damage estimation pipeline by comparing segmented satellite images to quantify class-wise flood-induced losses.
3. Integrated **RT-DETR** for UAV-based flood victim detection and combined satellite-derived flood maps with UAV search planning for efficient disaster response. :contentReference[oaicite:3]{index=3}

---

# Repository Structure

This repository contains the implementation of the complete integrated flood disaster management framework presented in the paper.
```
**Repository organization**


.
├── segmentation/
│   ├── dataset/
│   ├── training/
│   └── inference/
├── detection/
│   ├── dataset/
│   ├── training/
│   └── inference/
├── economic_damage/
├── integration/
├── assets/
├── notebooks/
└── README.md
```

```
---

# Software Components

| Module | Description | Code |
|---|---|---|
| Flood Segmentation | SegFormer-B3 for semantic segmentation of satellite imagery | *Coming Soon* |
| Economic Damage Estimation | Computes class-wise area loss and economic damage from segmented maps | *Coming Soon* |
| Flood Victim Detection | RT-DETR for detecting stranded people from UAV imagery | *Coming Soon* |
| Integrated Response Pipeline | Connects flood maps with UAV mission planning and victim localization | *Coming Soon* |

---

# Installation

**Operating System**


To be added


**Python Version**


To be added


**Requirements**


To be added


---

# Quick Start

```bash
# Clone repository
git clone <repository-url>

cd <repository>

# Install dependencies
pip install -r requirements.txt

# Example inference
python inference.py


*(Update commands after code release.)*

---

# Reproducing the Paper

## Case Study 1

**Flood Segmentation and Economic Damage Assessment**

```bash
# Add commands here


**Expected Output**


Segmented pre-flood image
Segmented post-flood image
Class-wise damage estimation
Economic loss report


---

## Case Study 2

**Flood Victim Detection**

```bash
# Add commands here


**Expected Output**


Detected flood victims
Bounding boxes
Confidence scores
Victim localization
```

---

# Datasets

## Satellite Image Segmentation

- **DeepGlobe Land Cover Classification Dataset**
- **Dubai Semantic Segmentation of Aerial Imagery Dataset**

Combined into an 11-class segmentation dataset.

---

## UAV Victim Detection

- **C2A Dataset (Flood Subset)**

Only flood-related images from the C2A dataset were used for training and evaluation. 

---

# Main Results

## Flood Segmentation

| Model | Mean Precision | Mean Recall | mIoU | Dice |
|------|------:|------:|------:|------:|
| SegFormer-B3 | **0.7049** | **0.7038** | **0.5908** | **0.7022** |


---

## Flood Victim Detection

| Model | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|------|------:|------:|------:|------:|
| RT-DETR-L | **0.9002** | **0.8575** | **0.8768** | **0.6526** |


---

# Trained Models

| Model | Description | Link |
|------|-------------|------|
| SegFormer-B3 | Flood segmentation model | https://github.com/Ashrif411/Segmentation_DeepGlobe-Dubai |
| RT-DETR-L | Flood victim detection model |https://github.com/Ashrif411/floodVictimDetection_c2aDataset |

---

# Citation

```bibtex
% To be added after publication
```

---

# License

```
To be added.
```

---

# Contact

**Corresponding Author**

Md. Ashrif Rahman Arian

Email: ashrif.arian@northsouth.edu

For questions, bug reports, or feature requests, please open an Issue in this repository.
