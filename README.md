# Camouflaged Object Detection and Classification using BGNet and OpenCLIP

A deep learning-based computer vision project for detecting and classifying camouflaged objects using a two-stage pipeline.

The project first performs **camouflaged object segmentation** using **BGNet with a ResNet-50 backbone**. The predicted segmentation mask is then processed to extract the object, which is finally classified using **OpenCLIP's zero-shot image classification** capability.

---

# Project Overview

Camouflaged Object Detection (COD) is a challenging computer vision task because the object has a very similar appearance to its surrounding background.

This project follows a two-stage pipeline:

- Stage 1: Detect the camouflaged object using **BGNet + ResNet-50 Backbone**
- Stage 2: Classify the detected object using **OpenCLIP Zero-Shot Classification**

Unlike traditional approaches, no separate classifier is trained. OpenCLIP directly predicts the object class using text prompts.

---

# Project Pipeline

```
Input Image
      │
      ▼
BGNet (ResNet-50 Backbone)
      │
      ▼
Segmentation Mask
      │
      ▼
Binary Mask Generation
      │
      ▼
Bounding Box Extraction
      │
      ▼
Object Cropping
      │
      ▼
OpenCLIP
(Zero-Shot Classification)
      │
      ▼
Final Predicted Class
```

---

# Features

- Camouflaged Object Segmentation
- BGNet Architecture
- ResNet-50 Backbone
- Binary Mask Generation
- Bounding Box Extraction
- Object Cropping
- OpenCLIP Zero-Shot Classification
- Benchmark Dataset Evaluation
- Jupyter Notebook Implementation

---

# Repository Structure

```
Camouflage_Object_Detection/
│
├── Notebook/
│   └── camouflage-object-detection.ipynb
│
├── Outputs/
│   ├── Predictions
│   ├── Segmentation Masks
│   └── Sample Results
│
├── README.md
├── Datasets.md
├── Evaluation.md
├── requirements.txt
└── .gitignore
```

---

# Datasets

The project was evaluated on the following benchmark datasets.

- CAMO
- CHAMELEON
- COD10K
- NC4K

More information is available in **Datasets.md**.

---

# Evaluation Results

| Dataset | S-measure | wF-measure | MAE |
|----------|----------:|-----------:|----:|
| CAMO | 0.8121 | 0.7486 | 0.0733 |
| CHAMELEON | **0.9012** | **0.8504** | **0.0267** |
| COD10K | 0.8307 | 0.7218 | 0.0326 |
| NC4K | 0.8510 | 0.7880 | 0.0444 |

Complete evaluation metrics are available in **Evaluation.md**.

---

# Technologies Used

- Python
- PyTorch
- BGNet
- ResNet-50
- OpenCLIP
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

---

# Installation

Clone the repository

```bash
git clone https://github.com/mohantripathi90706-svg/Camouflage_Object_Detection.git
```

Move to project directory

```bash
cd Camouflage_Object_Detection
```

Install required packages

```bash
pip install -r requirements.txt
```

---

# How to Run

1. Clone this repository.
2. Install all dependencies.
3. Open the notebook inside the **Notebook** folder.
4. Execute all cells sequentially.
5. The generated masks and predictions will be saved inside the **Outputs** folder.

---

# Future Improvements

- Fine-tuning BGNet on custom datasets
- Prompt engineering for OpenCLIP
- Real-time inference
- Web application deployment
- Model optimization for edge devices

---

# Author

**Mohan Tripathi**

B.Tech Computer Science and Engineering

GitHub: https://github.com/mohantripathi90706-svg

---

# Acknowledgements

- BGNet for camouflaged object segmentation.
- ResNet-50 backbone for feature extraction.
- OpenCLIP for zero-shot image classification.
- Publicly available Camouflaged Object Detection benchmark datasets.
