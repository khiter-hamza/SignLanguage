🖐️ Sign Language MNIST Classifier (From Scratch)

This repository implements a Convolutional Neural Network (CNN) to classify hand gestures from the Sign Language MNIST dataset.
The project focuses on explicit data handling and preprocessing, avoiding high-level dataset abstractions to demonstrate a strong understanding of the complete deep learning workflow.

🎯 Overview

The Sign Language MNIST dataset is distributed in raw CSV format and contains non-sequential class labels due to missing motion-based gestures.
This project addresses those constraints by building a custom data pipeline and training a CNN using PyTorch Lightning for clarity, scalability, and reproducibility.

🚀 Key Features

🧩 Custom Dataset Implementation
Manually parses CSV files, reshapes flattened pixel vectors into 28×28 grayscale images, and converts them into tensors.

🔢 Label Engineering
Automatically remaps labels from 0–24 to 0–23, accounting for the absence of the J and Z gestures.

🎨 Manual Preprocessing & Augmentation

Grayscale normalization to the [-1, 1] range

Random image rotation (±10°) applied to training data

⚡ Modern Training Workflow
Uses PyTorch Lightning to cleanly separate model definition, data handling, and training logic.

🛠️ Pipeline Summary

📥 Data Acquisition
Dataset is downloaded using kagglehub.

🔄 Preprocessing

CSV parsing

Reshaping 784 → 28×28

Normalization

Data augmentation (training only)

📦 Data Loading

Training batch size: 64

Test batch size: 1000

🧠 Model Training

CNN implemented in PyTorch

Training and evaluation managed via PyTorch Lightning

📊 Dataset Information
Feature	Description
Image Size	28 × 28 (Grayscale)
Training Samples	27,455
Test Samples	7,172
Classes	24 (A–Y, excluding J and Z)
Data Format	CSV
📦 Installation
Requirements

Python ≥ 3.8

PyTorch

PyTorch Lightning

Pandas

NumPy

Kagglehub

Setup
git clone https://github.com/your-username/sign-language-from-scratch.git
cd sign-language-from-scratch
pip install torch torchvision lightning pandas matplotlib kagglehub

▶️ Usage

Launch Jupyter Notebook and run the provided .ipynb file:

jupyter notebook


The notebook performs:

Dataset download

Preprocessing and augmentation

Model training

Evaluation

🎓 Purpose

This project is intended to demonstrate:

A solid understanding of computer vision fundamentals

Manual handling of non-standard datasets

Clean and scalable deep learning code design

Practical CNN implementation for image classification
