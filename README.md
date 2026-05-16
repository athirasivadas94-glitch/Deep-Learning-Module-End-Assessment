# Deep-Learning-Module-End-Assessment
Deep Learning Module End Assessment

# Diabetes Progression Prediction using ANN

## Project Overview

This project focuses on predicting diabetes progression using an Artificial Neural Network (ANN) model built with the Diabetes dataset available in the scikit-learn library.

The objective is to analyze how different medical features influence diabetes progression and evaluate the effectiveness of ANN-based regression models.

---

# Dataset

The dataset used in this project is the Diabetes dataset from scikit-learn.

## Features

The dataset contains the following independent variables:

* age
* sex
* bmi
* bp
* s1
* s2
* s3
* s4
* s5
* s6

## Target Variable

* Disease progression measure after one year.

---

# Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras

---

# Project Workflow

## 1. Loading and Preprocessing

* Loaded the Diabetes dataset from sklearn.
* Checked for missing values.
* Normalized features using StandardScaler.

## 2. Exploratory Data Analysis (EDA)

* Visualized feature distributions.
* Generated correlation heatmap.
* Analyzed relationships between features and target variable.

## 3. Building the ANN Models

Two ANN architectures were implemented:

### Original ANN Model

* Hidden Layer 1: 64 neurons (ReLU)
* Hidden Layer 2: 32 neurons (ReLU)
* Output Layer: 1 neuron (Linear)

### Better ANN Model

* Hidden Layer 1: 32 neurons (ReLU)
* Hidden Layer 2: 16 neurons (ReLU)
* Output Layer: 1 neuron (Linear)
* Early stopping added to reduce overfitting.
* Lower learning rate used for stable convergence.

---

# Model Training

## Training Configuration

* Optimizer: Adam
* Loss Function: Mean Squared Error (MSE)
* Metric: Mean Absolute Error (MAE)
* Validation Split: 20%
* Epochs: 100
* Batch Size: 16

---

# Model Evaluation

## Original ANN Model Results

| Metric                   | Value   |
| ------------------------ | ------- |
| Mean Squared Error (MSE) | 2796.89 |
| R² Score                 | 0.4721  |

### Interpretation

* The original ANN model achieved moderate prediction performance.
* The model explained approximately 47% of the variance in diabetes progression.
* The architecture balanced learning capacity and generalization effectively.

---

## Better ANN Model Results

| Metric                   | Value   |
| ------------------------ | ------- |
| Mean Squared Error (MSE) | 3670.31 |
| R² Score                 | 0.3072  |

### Interpretation

* The simplified ANN model reduced overfitting compared to the deeper ANN model.
* However, performance was slightly lower than the original ANN model.
* The model explained approximately 31% of the variance in diabetes progression.

---

# Comparison of Models

| Model              | MSE     | R² Score |
| ------------------ | ------- | -------- |
| Original ANN Model | 2796.89 | 0.4721   |
| Better ANN Model   | 3670.31 | 0.3072   |

## Observation

* The original ANN model performed better overall.
* Increasing model complexity did not improve performance due to the small dataset size.
* Simpler architectures can generalize better for limited medical datasets.

---

# Visualization

The project includes:

* Feature distribution plots
* Correlation heatmap
* Actual vs Predicted value plots
* Training vs Validation loss curves

---

# Conclusion

This project demonstrates the use of Artificial Neural Networks for diabetes progression prediction.

Key findings:

* ANN models can learn useful patterns from medical data.
* Model complexity must match dataset size.
* Overly deep neural networks may lead to overfitting on small datasets.
* The original ANN model achieved the best balance between prediction accuracy and generalization.

The project highlights the importance of preprocessing, architecture selection, and hyperparameter tuning in healthcare prediction tasks.

---

# Future Improvements

Possible future enhancements include:

* Hyperparameter tuning
* Cross-validation
* Feature selection
* Ensemble learning methods
* Advanced regression architectures

---

# Author

Diabetes Progression Prediction using ANN with the Diabetes Dataset from scikit-learn.

