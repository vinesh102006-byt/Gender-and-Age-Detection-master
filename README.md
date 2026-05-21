# Gender and Age Detection Using Deep Learning

## Project Overview

This project is a **Gender and Age Detection System** developed using Python, OpenCV, and Deep Learning.

The system detects human faces from an image and predicts:
- Gender
- Age Group

using pre-trained Deep Learning models.

The project uses OpenCV’s DNN module with pre-trained Caffe and TensorFlow models.

---

# Features

- Face Detection
- Gender Prediction
- Age Prediction
- Deep Learning-based classification
- Image processing using OpenCV
- Bounding box visualization
- Real-time prediction display
- Works in Google Colab

---

# Technologies Used

## Programming Language
- Python

## Libraries Used

- OpenCV
- NumPy
- argparse
- math

---

# Deep Learning Models Used

The project uses:

- OpenCV DNN Face Detector
- Age Detection CNN Model
- Gender Detection CNN Model

---

# Project Structure

```bash
Gender-and-Age-Detection/
│
├── age_deploy.prototxt
├── age_net.caffemodel
├── gender_deploy.prototxt
├── gender_net.caffemodel
├── opencv_face_detector.pbtxt
├── opencv_face_detector_uint8.pb
├── kid2.jpg
├── gender_age_detection.py
├── README.md
└── requirements.txt
```

---

# How the Project Works

The system follows these steps:

1. Load Deep Learning Models
2. Detect Faces from Image
3. Extract Face Region
4. Predict Gender
5. Predict Age Group
6. Display Results on Image

---

# Face Detection

The project uses OpenCV DNN face detector to identify faces in the image.

The detected face is highlighted using a rectangle.

Example:

```python
cv2.rectangle(frameOpencvDnn,
             (x1,y1),
             (x2,y2),
             (0,255,0),
             2)
```

---

# Age Categories

The model predicts the following age groups:

| Age Group |
|------------|
| 0-2 |
| 4-6 |
| 8-12 |
| 15-20 |
| 25-32 |
| 38-43 |
| 48-53 |
| 60-100 |

---

# Gender Categories

The model predicts:
- Male
- Female

---

# Installation Guide

## Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/gender-age-detection.git
```

---

## Step 2: Navigate to Project Folder

```bash
cd gender-age-detection
```

---

## Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

---

# Requirements File

Create a file named `requirements.txt` and add:

```txt
opencv-python
numpy
matplotlib
```

---

# Running the Project

Run the Python file using:

```bash
python gender_age_detection.py
```

---

# Working in Google Colab

This project is also compatible with Google Colab.

To display images in Colab:

```python
from google.colab.patches import cv2_imshow
```

---

# Deep Learning Workflow

## 1. Load Models

The following models are loaded:

```python
faceNet = cv2.dnn.readNet(faceModel, faceProto)
ageNet = cv2.dnn.readNet(ageModel, ageProto)
genderNet = cv2.dnn.readNet(genderModel, genderProto)
```

---

# Face Detection Process

The image is converted into a blob using:

```python
blob = cv2.dnn.blobFromImage()
```

The face detector predicts face locations.

---

# Gender Prediction

The gender prediction model classifies the detected face into:
- Male
- Female

Example:

```python
genderPreds = genderNet.forward()
```

---

# Age Prediction

The age prediction model predicts the age category.

Example:

```python
agePreds = ageNet.forward()
```

---

# Output Example

Example prediction:

```text
Gender: Male
Age: 25-32 years
```

---

# Image Output

The final image displays:
- Face bounding box
- Predicted gender
- Predicted age

Example label:

```text
Male, (25-32)
```

---

# Visualization

The detected face is highlighted using OpenCV functions.

Example:

```python
cv2.putText(resultImg,
           f'{gender}, {age}',
           (faceBox[0], faceBox[1]-10),
           cv2.FONT_HERSHEY_SIMPLEX,
           0.8,
           (0,255,255),
           2)
```

---

# Model Files Used

| File Name | Purpose |
|------------|----------|
| opencv_face_detector.pbtxt | Face detector configuration |
| opencv_face_detector_uint8.pb | Face detector model |
| age_deploy.prototxt | Age model configuration |
| age_net.caffemodel | Age prediction model |
| gender_deploy.prototxt | Gender model configuration |
| gender_net.caffemodel | Gender prediction model |

---

# Sample Workflow

1. Input image is loaded
2. Face is detected
3. Gender is predicted
4. Age is predicted
5. Results are displayed on image

---

# Future Improvements

Possible enhancements:
- Real-time webcam detection
- Multiple face detection
- Higher accuracy models
- Web application deployment
- Mobile app integration

---

# Learning Outcomes

By completing this project, you will learn:
- Computer Vision
- OpenCV DNN Module
- Deep Learning basics
- Image Processing
- Face Detection
- CNN-based classification

---

# Applications

This project can be used in:
- Smart surveillance systems
- Audience analytics
- Security systems
- Retail customer analysis
- Human-computer interaction

---

# GitHub Topics

Add these topics to your repository:

- python
- computer-vision
- deep-learning
- age-detection
- gender-detection
- opencv
- cnn
- face-detection
- machine-learning

---

# Author

**Vinesh R**

---

# License

This project is open-source and available under the MIT License.# Gender-and-Age-Detection-master
