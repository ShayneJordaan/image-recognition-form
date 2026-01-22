# Image Recognition Form

![Python](https://img.shields.io/badge/Python-3.11-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15-orange)
![Django](https://img.shields.io/badge/Django-4.2-green)

## Overview

**Image Recognition Form** is a personal machine learning project that demonstrates how a pretrained deep learning model can be integrated into a web application. The application allows users to upload an image through an HTML form, processes the image using a ResNet50-based model, and returns the top three predicted classes with confidence percentages.

This project was built while working through a course, which guided the overall structure and approach, and also allowed me to explore machine learning hands-on.

---

## Motivation

I built this project to explore the machine learning space and to show that I am not only interested in ML, but also able to quickly learn and apply new technologies. The goal was to connect a real ML model to a functional web interface rather than keeping everything isolated in notebooks.

---

## Tech Stack

- **Backend:** Python, Django
- **Machine Learning:** TensorFlow, Keras (ResNet50 pretrained model)
- **Frontend:** HTML
- **Image Processing:** scikit-image
- **Dataset:** Kaggle dataset (included in the project folder)

---

## How It Works

1. The user uploads an image through an HTML form.
2. The image is saved into the project directory.
3. The Django URL handler passes the image to the processing logic.
4. The image is resized to **240 × 240** and converted into vectors readable by the Keras model.
5. The pretrained ResNet50 model performs inference on the image.
6. The top three predictions are generated.
7. The results are processed in `views.py` and rendered on a new HTML page.

---

## Output

The application displays:

- **Top 3 predicted labels**
- **Confidence percentage** for each prediction  
  (formatted as `Class Name – % confidence`)

The user must wait for inference to complete before results are shown. Processing time depends on the performance of the user’s machine.

---

## Setup & Installation

### Prerequisites

- Python (Anaconda recommended)
- pip

### Installation

Run the following commands in your terminal:

```bash
pip install django
pip install tensorflow
pip install keras
pip install scikit-image
```
