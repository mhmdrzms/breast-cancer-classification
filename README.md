# Breast Cancer Classification Using Perceptron and ADALINE

## Overview

This project explores binary classification using the Breast Cancer Wisconsin dataset. Three learning algorithms are implemented and evaluated: Perceptron, Online ADALINE, and Batch ADALINE.

The main objective is to investigate how feature standardization, learning algorithms, and learning rates affect classification performance and numerical stability.

## Dataset

The project uses the Breast Cancer Wisconsin dataset.

- **Samples:** 569
- **Features:** 30 numerical features
- **Classes:** Benign and Malignant
- **Training samples:** 341
- **Validation samples:** 114
- **Test samples:** 114

## Implemented Algorithms

- Perceptron
- Online ADALINE
- Batch ADALINE

All three algorithms are implemented from scratch using Python and NumPy.

## Experiments

### 1. Perceptron: Raw vs. Standardized Features

Comparison of classification performance before and after feature standardization.

### 2. ADALINE: Online and Batch Learning

Evaluation of Online and Batch ADALINE, including their performance, convergence behavior, and computational time.

### 3. Hessian Eigenvalues and Learning Rate Stability

Analysis of Hessian eigenvalues to estimate the maximum stable learning rate, followed by experiments with different learning-rate multipliers.

### 4. Decision Boundary Visualization

Visualization and comparison of decision boundaries using:
- Two selected features: Mean Radius and Mean Texture
- All 30 dataset features

## Key Results

Test-set results using standardized features:

| Algorithm | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Perceptron | 92.98% | 90.48% | 90.48% |
| Online ADALINE | 92.11% | 97.14% | 80.95% |
| Batch ADALINE | 96.49% | 100% | 90.48% |

Batch ADALINE achieved the highest test accuracy among the evaluated models.

Feature standardization also significantly improved numerical stability and classification performance.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `breast_cancer.ipynb` using Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

## Disclaimer

This project is an educational machine learning experiment and is not intended for medical diagnosis or clinical decision-making.
