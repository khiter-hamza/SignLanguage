🖐️ Sign Language MNIST Classifier (From Scratch)

This repository implements a Convolutional Neural Network (CNN) to classify hand gestures from the Sign Language MNIST dataset.
The project focuses on building the entire data pipeline from scratch, including dataset parsing, label engineering, and augmentation, while using PyTorch Lightning for a modern and reproducible training workflow.

🚀 Project Highlights
🔧 Built From Scratch

Unlike approaches that rely on torchvision.datasets, this project explicitly implements:

Custom Dataset Core
A manual SignLanguageMNISTDataset class that:

Reads raw CSV files

Converts 1D pixel arrays into 28 × 28 grayscale images

Handles label inconsistencies in the dataset

Label Engineering
Automatic remapping of labels from 0–24 → 0–23, accounting for the absence of ‘J’ and ‘Z’ gestures (which require motion and are excluded from the dataset).

Custom Augmentation Pipeline
Manually configured preprocessing and augmentation:

Pixel normalization to the [-1, 1] range

Random image rotations (±10°) to improve generalization

Modern Training Workflow
Uses PyTorch Lightning to provide:

Clean separation of model, data, and training logic

Scalable and reproducible experimentation

Simplified training and evaluation loops

🛠️ Architecture Overview

The project follows a standard deep learning workflow for image classification:

1. Data Ingestion

Downloads the Sign Language MNIST dataset using kagglehub

2. Preprocessing

Reads pixel values from CSV files

Reshapes data into 28 × 28 images

Normalizes grayscale values to [-1, 1]

Applies random rotations (10°) to training data

3. Data Loading

Custom DataLoader configuration

Batch size: 64 (training)

Batch size: 1000 (testing)

4. Model Training

CNN implemented in PyTorch

Training and evaluation managed by PyTorch Lightning

📦 Installation & Setup
Prerequisites

Python 3.8+

PyTorch

PyTorch Lightning

Pandas

NumPy

Kagglehub

Clone the Repository
git clone https://github.com/your-username/sign-language-from-scratch.git
cd sign-language-from-scratch

Install Dependencies
pip install torch torchvision lightning pandas matplotlib kagglehub

Run the Project

Open the provided .ipynb notebook in Jupyter Notebook or VS Code.
The notebook will:

Download the dataset

Preprocess the data

Train and evaluate the CNN model

📊 Dataset Information

Training samples: 27,455

Test samples: 7,172

Image size: 28 × 28 grayscale

Classes: 24 (A–Y, excluding J and Z)

Format: CSV (pixel-wise)

Feature	Description
Input Shape	28 × 28 (Grayscale)
Classes	24 (Remapped 0–23)
Data Format	CSV
🎯 Project Goal

This project is intended to demonstrate:

A deep understanding of data preprocessing

Manual handling of non-standard datasets

Clean and scalable deep learning project structure

Practical application of CNNs for image classification
