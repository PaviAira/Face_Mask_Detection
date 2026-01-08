

# 😷 Image Processing Project - Face Mask Detection Using Deep Learning

## 📌 Project Overview

Face Mask Detection is a computer vision and deep learning–based project that detects whether a person is **wearing a face mask or not** in real time using a webcam.
The system uses **OpenCV** for face detection and **Convolutional Neural Networks (CNNs)** built with **TensorFlow/Keras** for mask classification.

This project was developed as a **mini project** to demonstrate the practical application of **Deep Learning, Computer Vision, and Real-Time Image Processing**.

---

## 🎯 Objectives

* Detect human faces from live video streams
* Classify faces into:

  * **With Mask**
  * **Without Mask**
* Display real-time results with bounding boxes and confidence scores
* Improve public health safety monitoring using AI

---

## 🧠 Technologies Used

* **Python**
* **OpenCV** – Face detection & real-time video processing
* **TensorFlow / Keras** – Deep learning and CNN model
* **NumPy** – Numerical computations
* **ImageDataGenerator** – Data augmentation

---

## 🏗️ System Architecture

```
Webcam Input
     ↓
Face Detection (OpenCV)
     ↓
Image Preprocessing
     ↓
CNN Model (Mask / No Mask)
     ↓
Result Display (Bounding Box + Label)
```

---

## 🧪 Model Architecture (CNN)

```
Input Image (224x224)
↓
Conv2D + ReLU
↓
MaxPooling
↓
Conv2D + ReLU
↓
MaxPooling
↓
Flatten
↓
Dense (128) + ReLU
↓
Dropout (0.5)
↓
Dense (Output Layer) + Softmax
```

---


## ⚙️ Software Requirements

### 💻 Operating System

* Windows 10 / 11
* Linux (Ubuntu recommended)
* macOS

### 🧑‍💻 Programming Language

* **Python 3.7 – 3.10**

| Library    | Purpose                        |
| ---------- | ------------------------------ |
| TensorFlow | Deep learning framework        |
| Keras      | CNN model creation             |
| OpenCV     | Face detection & webcam access |
| NumPy      | Array and matrix operations    |
| OS         | File and directory handling    |

---

## 🖥️ Hardware Requirements

### 🔹 Minimum Requirements

* **Processor:** Intel i3 / AMD Ryzen 3
* **RAM:** 4 GB
* **Camera:** Integrated or USB Webcam
* **Storage:** 1 GB free disk space

### 🔹 Recommended Requirements

* **Processor:** Intel i5 / Ryzen 5 or higher
* **RAM:** 8 GB or more
* **GPU:** Optional (NVIDIA GPU for faster training)
* **Camera:** HD Webcam

---


## 📊 Results

* Accurate detection of masked and unmasked faces
* Real-time classification with bounding boxes
* Efficient performance under normal lighting conditions

---

## 🚀 Future Enhancements

* Improve accuracy with larger datasets
* Deploy as a web or mobile application
* Add face recognition integration
* Optimize for low-light conditions



