Breast Cancer Detection Using Deep Learning

This repository contains an end-to-end implementation of a Convolutional Neural Network (CNN) model developed for binary classification of breast cancer images. The model classifies input images into two categories: Cancer and Non-Cancer.
The project has been developed in Google Colab using Python, TensorFlow, and essential image processing libraries.

This repository is maintained by Akshat Agrawal, Madhav Institute of Technology and Science (MITS), Gwalior.

1. Project Overview

Breast cancer remains one of the leading causes of mortality among women worldwide. Early detection significantly increases the chances of successful treatment. This project explores the use of deep learning techniques to classify medical images into cancerous and non-cancerous categories.

The implemented CNN model is built from scratch without using pre-trained architectures. The workflow includes dataset upload, preprocessing, model training, performance visualization, and classification of new images.

The code provided in this repository is designed to be run in Google Colab, enabling easy image upload and GPU support.

2. Features

Upload custom datasets directly using Google Colab's file upload interface.

Automatic preprocessing of images including resizing, RGB conversion, and array transformation.

CNN architecture built entirely from scratch using TensorFlow/Keras.

Model trained using binary cross-entropy loss and the Adam optimizer.

Visualization of training accuracy and loss over epochs.

Classification of multiple new images uploaded by the user.

CNN architecture diagram generation using plot_model.

Additional visual diagrams for understanding the model structure using Plotly.

Supports end-to-end execution within a single notebook.

3. Technical Details
3.1 Image Preprocessing

The uploaded images (cancer and non-cancer) undergo:

RGB conversion

Resizing to 224×224

Conversion to NumPy arrays

Batch dimension expansion

The preprocessing ensures that all images match the model’s input size and format.

3.2 Model Architecture

The primary CNN model consists of:

Convolutional layers with ReLU activation

Max-Pooling layers

Flatten layer

Dense layers

Sigmoid output layer for binary classification

Optimizer: Adam
Loss function: Binary Cross-Entropy
Evaluation Metric: Accuracy

An extended architecture version with dropout and an additional convolutional layer is also included for experimentation.

3.3 Model Training

The model is trained on the uploaded dataset for a specified number of epochs (default: 5).
Training history (accuracy and loss) is stored and visualized using Matplotlib.

3.4 Image Classification

Multiple new images can be uploaded for testing. Each image is preprocessed and passed through the trained model. Predictions are printed as:

Cancer

Non-Cancer

4. Visualizations Included

Training accuracy plot

Training loss plot

CNN architecture diagram using plot_model()

CNN architecture schematic using Plotly

These visualizations help understand both the performance and structure of the model.

5. Requirements

This project uses the following dependencies:

Python

TensorFlow / Keras

NumPy

Pillow (PIL)

Matplotlib

Plotly

Google Colab environment for file uploads

All necessary installations are included in the notebook.

6. How to Use

Clone this repository.

Open the .ipynb file in Google Colab.

Upload cancer and non-cancer image sets when prompted.

Train the model.

Visualize training graphs.

Upload new images for testing.

View the classification results printed in the output.

7. Project Purpose

The project is intended for academic learning and experimentation with deep learning techniques applied to medical image classification. It demonstrates how a CNN can be constructed, trained, visualized, and deployed for image-based diagnosis tasks.

This repository also serves as a portfolio-ready deep learning project showing full workflow implementation.
