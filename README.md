Breast Cancer Detection using Deep Learning

This repository contains a complete implementation of a Breast Cancer Detection System using a Convolutional Neural Network (CNN) built from scratch in Python, TensorFlow, and Keras. The project was developed by Akshat Agrawal, Madhav Institute of Technology and Science (MITS), Gwalior.

The system classifies breast images into two categories:

Cancer

Non-Cancer

The workflow includes uploading datasets, preprocessing images, training the CNN model, visualizing performance, and classifying new images.

Repository Structure
breast-cancer-detection-deep-learning/
│
├── breast_cancer.ipynb        # Main Google Colab notebook
├── cnn_architecture.png       # Model architecture visualization
├── cnn_model_architecture.png # Detailed CNN architecture
├── README.md                  # Project documentation
└── other files...             # Supporting files generated in Colab

Project Overview

This project demonstrates how to design and train a CNN model using custom image datasets. The workflow is entirely implemented in Google Colab, allowing users to upload images, train the model interactively, and preview classification results.

It focuses on:

Manual dataset upload (Cancer and Non-Cancer images)

Building CNN architectures step-by-step

Training and evaluating the model

Generating and visualizing model architecture diagrams

Classifying new images uploaded by the user

Plotting training accuracy and loss curves

Features
1. Image Upload System

Users upload:

Breast cancer images

Non-cancer images

These images are preprocessed to uniform size (224×224×3) and converted to arrays.

2. Image Preprocessing

The preprocessing pipeline includes:

Converting images to RGB

Resizing to match the model input

Flattening and expanding dimensions

Combining images into NumPy tensors

Creating labels (1 for Cancer, 0 for Non-Cancer)

3. CNN Model Development

You implemented multiple CNN architectures. The main model includes:

Conv2D → ReLU

MaxPooling2D

Conv2D → ReLU

MaxPooling2D

Flatten

Dense → ReLU

Dense → Sigmoid

The binary output predicts whether an image shows signs of cancer.

4. Model Training

The model is trained with:

Loss: Binary Crossentropy

Optimizer: Adam

Metric: Accuracy

Epochs: 5

Batch Size: 32

Training history is captured and plotted for analysis.

5. Performance Visualization

The notebook generates:

Training Accuracy Curve

Training Loss Curve

CNN Architecture Diagram (using plot_model and Plotly)

These visuals help understand model behavior and architecture depth.

6. Classification of New Images

Users can upload multiple new images after training.
For each image, the model:

Preprocesses the image

Predicts class probability

Outputs "Cancer" or "Non-Cancer"

Technical Details
Libraries Used

TensorFlow / Keras

NumPy

PIL (Pillow)

Matplotlib

Plotly

Google Colab files API

Input Requirements

Input images must be in JPG, PNG, or similar formats

Images are automatically converted to 224×224 RGB

Output

Printed classification result for each uploaded image

CNN architecture diagrams

Training curves

How to Run the Project
1. Open Notebook in Google Colab

Upload the breast_cancer.ipynb file to Google Colab.

2. Upload Dataset

When prompted:

Upload cancer images

Upload non-cancer images

3. Train the Model

Run the cell that starts model training.
Training history and accuracy/loss plots will appear.

4. Upload New Images

After training, upload your test images to classify them.

5. View Results

The notebook will display:

File name

Model prediction (Cancer / Non-Cancer)

Model Architecture Summary
Input

Shape: 224 × 224 × 3

Layers

Conv2D (32 filters, 3×3, ReLU)

MaxPooling2D (2×2)

Conv2D (64 filters, 3×3, ReLU)

MaxPooling2D (2×2)

Flatten

Dense (128 units, ReLU)

Dense (1 unit, Sigmoid)

Future Enhancements

Introduce data augmentation for improved generalization

Add separate training/validation/test split

Save and export trained model (.h5)

Add Grad-CAM/XAI for heatmap-based analysis

Deploy model via Gradio or Streamlit

Improve architecture with transfer learning (e.g., VGG16, ResNet50)
