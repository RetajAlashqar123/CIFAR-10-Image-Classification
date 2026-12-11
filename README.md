# CIFAR-10 Image Classification

## Project Overview

An academic group project completed as part of the DS3122 Data Modeling course at Umm Al-Qura University.

The project investigates the performance of classical machine learning, deep learning, and transfer learning approaches in classifying images with high visual variability.

## Project Notebook

The complete implementation, model training, evaluation, and experimental results are available in Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1OlDjTxQtKhQnk1eyy0SJcKqa0ATQC0rA?usp=sharing)

## Dataset

This project uses the [CIFAR-10 dataset](https://cave.cs.toronto.edu/kriz/cifar.html), a widely used benchmark for image classification and computer vision.

- **Total images:** 60,000
- **Image dimensions:** 32 × 32 RGB
- **Number of classes:** 10
- **Training set:** 42,000 images (70%)
- **Validation set:** 9,000 images (15%)
- **Test set:** 9,000 images (15%)

**Classes:** Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.

**Official Dataset:** [Download CIFAR-10](https://cave.cs.toronto.edu/kriz/cifar.html)
## Models Implemented

- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Feedforward Neural Network (FNN)
- Convolutional Neural Network (CNN)
- MobileNetV2 (Transfer Learning)

## Experimental Results


### Model Performance Comparison

![Model Comparison](https://github.com/RetajAlashqar123/CIFAR-10-Image-Classification/blob/main/Results/model_comparison.png)

### Final Model Ranking

![Model Ranking](https://github.com/RetajAlashqar123/CIFAR-10-Image-Classification/blob/main/Results/model_ranking.png)

| Model | Test Accuracy | Macro F1-score |
|---|---:|---:|
| MobileNetV2 | 87.22% | 0.87 |
| CNN | 80.90% | 0.81 |
| SVM | 55.02% | 0.55 |
| Random Forest | 47.53% | 0.47 |
| Feedforward NN | 41.11% | 0.40 |
| Decision Tree | 30.41% | 0.30 |

## My Contribution

My primary responsibility was developing, evaluating, and optimizing the MobileNetV2 transfer learning model.

- Implemented transfer learning using pretrained ImageNet weights.
- Extracted and combined features from three different network depths.
- Applied data augmentation, dropout, and L2 regularization to improve generalization.
- Implemented validation-based checkpoint selection and mirror-averaged predictions.
- Improved test accuracy from 84.21% to 87.22%.
- Reduced the classifier to 20,490 trainable parameters.
- Achieved a training–validation accuracy gap of 1.34 percentage points.
- Contributed to the final report, performance analysis, and conclusion.

## Key Findings

MobileNetV2 achieved the highest accuracy among the six evaluated models. The results demonstrate the potential of transfer learning and convolutional feature extraction for image classification.

Visually similar classes, particularly animal categories, remained challenging. The findings are specific to the experimental split and evaluation settings. The original and revised MobileNetV2 models were evaluated on the same test set.

## Technologies Used

- Python
- TensorFlow
- Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Future Work

- Fine-tuning pretrained network layers.
- Exploring alternative pretrained architectures.
- Improving data augmentation techniques.
- Repeating experiments using different random seeds.

## Academic Information

University: Umm Al-Qura University

Department: Data Science

Course: DS3122 — Data Modeling

Completed: December 2026
