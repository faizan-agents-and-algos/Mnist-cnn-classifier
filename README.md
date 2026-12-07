# MNIST Handwritten Digit Classifier

A machine learning and deep learning project that classifies handwritten digits (0-9) from the MNIST dataset. It compares a classical ML baseline (Logistic Regression) against a Convolutional Neural Network (CNN).

## Overview
- **Task:** Multi-class image classification (10 classes)
- **Dataset:** MNIST, 60,000 training and 10,000 test images (28x28 grayscale)
- **Models:** Logistic Regression (baseline) vs. CNN (TensorFlow/Keras)

## Model Architecture (CNN)
| Layer | Details |
|-------|---------|
| Conv2D | 32 filters, 3x3, ReLU |
| MaxPooling2D | 2x2 |
| Conv2D | 64 filters, 3x3, ReLU |
| MaxPooling2D | 2x2 |
| Flatten | - |
| Dropout | 0.3 |
| Dense | 128 units, ReLU |
| Dense | 10 units, Softmax |

Optimizer: Adam | Loss: Sparse Categorical Crossentropy | Epochs: 8 | Batch size: 128

## Results
| Model | Test Accuracy |
|-------|---------------|
| Logistic Regression | ~90-92% |
| CNN | ~99% |

(Replace with your exact numbers after running the notebook.)

## What the notebook covers
1. Data loading and visualization
2. Preprocessing (normalization, reshaping)
3. Baseline model (Logistic Regression)
4. CNN design and training
5. Evaluation: accuracy/loss curves, confusion matrix, classification report
6. Error analysis on misclassified digits
7. Saving the trained model

## How to run
**Google Colab (easiest):** open `mnist_cnn_classifier.ipynb` in Colab and choose Runtime > Run all.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook mnist_cnn_classifier.ipynb
```

## Conclusion
The CNN clearly outperforms Logistic Regression because convolutional layers learn spatial features such as edges and curves, while Logistic Regression treats every pixel independently.

## Future Work
- Data augmentation
- Deeper architectures and hyperparameter tuning
- Testing on Fashion-MNIST and CIFAR-10

## Author
Muhammad Faizan | AI/ML Student
