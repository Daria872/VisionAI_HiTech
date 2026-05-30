# VisionAI – AI-Powered Multi-Class Image Classification System

## Overview

VisionAI is a deep learning-based image classification web application that identifies and categorizes images into multiple classes using a trained Convolutional Neural Network (CNN). The application allows users to upload images and receive real-time predictions through a simple and interactive interface.

The project demonstrates the integration of Computer Vision, Machine Learning, and Web Development to build an end-to-end intelligent image recognition system.

## Objective

The primary objective of VisionAI is to automate image classification using deep learning techniques. The system is designed to analyze visual content and accurately classify images into predefined categories, showcasing practical applications of artificial intelligence in image recognition.

## Features

VisionAI supports multi-class image classification, real-time image prediction, cloud deployment, and an intuitive user interface. The application is capable of recognizing images from categories such as Buildings, Forests, Fruits, Glaciers, Mountains, Streets, and Vegetables.

## Dataset

The model was trained on a diverse image dataset containing seven categories:

Building

Forest

Fruit

Glacier

Mountain

Street

Vegetable

The dataset was preprocessed using image resizing, normalization, and augmentation techniques to improve model accuracy and generalization.

## Tech Stack

**Frontend:** HTML, CSS, JavaScript

**Backend:** Python, Flask

**Machine Learning:** TensorFlow, Keras, CNN

**Deployment:** Google Cloud Run

## Project Structure

```text
VisionAI_HiTech/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   ├── script.js
│   └── uploads/
│
└── model/
    ├── model.h5
    └── labels.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Daria872/VisionAI_HiTech.git
cd VisionAI_HiTech
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

## Applications

VisionAI can be used for image categorization, educational AI projects, computer vision demonstrations, environmental scene recognition, and automated visual content analysis.

## Future Enhancements

Future improvements include adding more image categories, integrating transfer learning models such as MobileNet and ResNet, displaying confidence scores, supporting batch predictions, and developing a mobile-friendly version of the application.

## Live Demo

https://visionai-857474536178.asia-southeast1.run.app

## Author

**Daria**

Developed as a Computer Vision and Deep Learning project using TensorFlow, Keras, Flask, and Google Cloud Run.
