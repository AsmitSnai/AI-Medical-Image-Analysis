# 🩺 AI-Powered Medical Image Analysis System

An industry-oriented Deep Learning project that automates the detection of Pneumonia from Chest X-Ray images using Convolutional Neural Networks (CNNs) and Transfer Learning.

## 📌 Problem Statement
Radiologists process hundreds of scans daily, leading to visual fatigue and potential diagnostic delays. This project acts as an AI-assistant, providing a high-confidence "second opinion" in milliseconds to help triage urgent cases.

## 🛠️ Tech Stack
* **Language:** Python
* **Deep Learning Framework:** TensorFlow / Keras
* **Model Architecture:** MobileNetV2 (Transfer Learning)
* **Computer Vision:** OpenCV, PIL
* **Data Visualization:** Matplotlib

## 📊 Dataset
The model was trained on the [Kaggle Chest X-Ray Images (Pneumonia) dataset](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia). It contains thousands of verified pediatric chest X-rays.

## ⚙️ Architecture
1. **Data Pipeline:** ImageDataGenerator for dynamic scaling and batching.
2. **Feature Extraction:** Pre-trained weights from MobileNetV2 capture spatial hierarchies (edges, lung opacities).
3. **Classification Head:** Custom Dense layers with a Sigmoid activation for binary classification (Normal vs. Pneumonia).

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/AI-Medical-Image-Analysis.git](https://github.com/YOUR_USERNAME/AI-Medical-Image-Analysis.git)