1️⃣ Dyslexia Detection using Handwriting Analysis
# Detecting Dyslexia from Handwriting using Deep Learning

## Overview
This project implements an interpretable deep learning system for screening dyslexia through handwriting pattern analysis. The model learns spatial stroke-level features from handwritten characters and provides visual explanations for predictions using explainable AI techniques.

The goal of the project is to assist early dyslexia detection by analyzing handwriting patterns using computer vision and deep learning.

---

## Key Features
- CNN-based handwriting classification model
- Attention-enhanced architecture using **CBAM**
- Explainable AI using **Grad-CAM**
- Visualization of stroke-level prediction regions
- End-to-end handwriting classification pipeline

---

## Technologies Used
- Python
- PyTorch / TensorFlow
- MobileNetV2
- CBAM (Convolutional Block Attention Module)
- Grad-CAM
- OpenCV
- NumPy

---

## Model Architecture
The architecture combines feature extraction and attention mechanisms to focus on relevant handwriting regions.


Handwritten Image
↓
CNN Feature Extractor (MobileNetV2)
↓
Attention Module (CBAM)
↓
Fully Connected Layer
↓
Classification Output
↓
Grad-CAM Visualization


---

## Dataset
The dataset contains handwritten samples categorized into:

- **Normal handwriting**
- **Reversal patterns**
- **Corrected writing**

Dataset sources include:
- NIST Special Database 19
- Kaggle A–Z Handwritten Alphabet Dataset
- Dyslexic handwriting samples

---

## Project Structure


dyslexia-detection/
│
├── models/
│ └── mobilenet_cbam.py
│
├── train.py
├── inference.py
├── dataset_loader.py
│
├── utils/
│ └── gradcam.py
│
├── requirements.txt
└── README.md


---

## Installation

```bash
git clone https://github.com/yourusername/dyslexia-handwriting-detection.git
cd dyslexia-handwriting-detection
pip install -r requirements.txt
Training
python train.py
Inference
python inference.py --image sample.png
Explainability

Grad-CAM is used to highlight the handwriting regions influencing model predictions.

Example output:
Highlighted strokes
Model attention regions
Prediction confidence


Future Improvements:
Multimodal learning (handwriting + linguistic patterns)
Transformer-based handwriting recognition
Mobile deployment for dyslexia screening
