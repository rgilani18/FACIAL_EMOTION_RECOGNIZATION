# Facial Emotion Recognition System

A deep learning-based Facial Emotion Recognition System developed as part of my Artificial Intelligence learning journey through the Genify AI/ML Course.

This project focuses on solving a real-world computer vision problem — detecting human emotions from facial images using Convolutional Neural Networks (CNNs).

# Project Overview

The model is trained on the FER-2013 dataset from Kaggle, which contains approximately 35,000 labeled grayscale images of size 48×48 pixels.

The system combines:

# Convolutional Neural Network (CNN) for feature extraction

   Artificial Neural Network (ANN) classifier

   Softmax activation for multi-class emotion prediction

The model predicts emotions such as:

Angry

Disgust

Fear

Happy

Sad

Surprise

Neutral

# Key Features
# Data Preprocessing

Pixel normalization (scaling between 0 and 1)

Reshaping images to 48×48×1

One-hot encoding of emotion labels

# Data Augmentation

To improve generalization and reduce class imbalance:

Horizontal flipping

Rotation transformations

# Model Evaluation

Training & validation accuracy plots

Loss curves

Confusion matrix analysis

# Tech Stack

Python

TensorFlow / Keras

NumPy

Pandas

Matplotlib

OpenCV

# Model Architecture Overview

Convolutional Layers (Feature Extraction)

MaxPooling Layers

Dropout Layers (to prevent overfitting)

Fully Connected Dense Layers

Softmax Output Layer


# Results

The model was evaluated using:

Accuracy metrics

Loss analysis

Confusion matrix visualization

Data augmentation significantly improved generalization performance.

