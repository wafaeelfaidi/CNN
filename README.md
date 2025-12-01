# CNN for MNIST Digit Classification

A Convolutional Neural Network (CNN) implementation for classifying handwritten digits from the MNIST dataset using Keras and TensorFlow.

## Overview

This project implements a deep learning model to recognize handwritten digits (0-9) from the MNIST dataset. The notebook includes complete data preprocessing, model architecture design, training, evaluation, and visualization of results.

## Features

- **MNIST Dataset Handling**: Automated loading and preprocessing of 70,000 handwritten digit images
- **Data Preprocessing**: 
  - Image reshaping for CNN input (28×28×1)
  - Pixel normalization (0-255 → 0-1)
  - One-hot encoding of labels
- **CNN Architecture**: Multi-layer convolutional neural network with:
  - Convolutional layers for feature extraction
  - MaxPooling layers for dimensionality reduction
  - Dense layers for classification
- **Model Training**: Complete training pipeline with optimization
- **Performance Visualization**: Training/validation metrics and predictions
- **Model Evaluation**: Comprehensive accuracy and loss analysis

## Requirements

```bash
numpy
matplotlib
keras
tensorflow
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/wafaeelfaidi/CNN.git
cd CNN
```

2. Install dependencies:
```bash
pip install numpy matplotlib keras tensorflow
```

## Usage

Open and run the Jupyter notebook:

```bash
jupyter notebook CNN.ipynb
```

The notebook is organized into sections:
1. **Import Libraries**: Load necessary dependencies
2. **Data Loading**: Import MNIST dataset
3. **Data Preprocessing**: Reshape, normalize, and encode data
4. **Model Architecture**: Build CNN structure
5. **Model Training**: Train the network
6. **Evaluation**: Assess model performance
7. **Visualization**: Plot results and predictions

## Model Architecture

The CNN consists of:
- Input layer: 28×28×1 grayscale images
- Convolutional layers: Feature extraction
- MaxPooling layers: Spatial dimension reduction
- Flatten layer: Convert 2D features to 1D
- Dense layers: Classification
- Output layer: 10 classes (digits 0-9)

## Dataset

**MNIST (Modified National Institute of Standards and Technology)**
- Training set: 60,000 images
- Test set: 10,000 images
- Image size: 28×28 pixels (grayscale)
- Classes: 10 (digits 0-9)

## Results

The model achieves high accuracy on the MNIST test set, with detailed performance metrics and visualizations available in the notebook.

## Author

Ouafae El Faidi

## License

This project is open source and available under the MIT License.
