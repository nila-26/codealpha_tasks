# CodeAlpha Machine Learning Internship

This repository contains the machine learning projects completed as part of my **CodeAlpha Internship** using **Google Colab**.

## Projects

### Task 1: Credit Scoring Model
- **Objective:** Predict the risk of serious loan delinquency using financial data.
- **Dataset:** Give Me Some Credit (`cs-training.csv`).
- **Algorithm:** Logistic Regression.
- **Feature Engineering:** Created a new `LatePayments` feature by combining late payment records.
- **Preprocessing:** Missing value handling and feature scaling.
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score and ROC-AUC.

### Task 3: Handwritten Character Recognition
- **Objective:** Recognize handwritten digits from images.
- **Dataset:** MNIST handwritten digit dataset.
- **Framework:** TensorFlow and Keras.
- **Model:** Artificial Neural Network (ANN).
- **Model Architecture:**
  - Flatten layer (28 × 28 images)
  - Dense layer with 128 neurons and ReLU activation
  - Output layer with 10 neurons and Softmax activation
- **Preprocessing:** Normalized pixel values by dividing by 255.
- **Optimizer:** Adam.
- **Loss Function:** Sparse Categorical Crossentropy.
- **Training:** 5 epochs.
- **Output:** Recognizes digits from 0 to 9.

### Task 4: Breast Cancer Prediction
- **Objective:** Predict whether a breast tumor is malignant or benign using medical data.
- **Dataset:** Scikit-learn Breast Cancer Wisconsin dataset.
- **Algorithm:** Random Forest Classifier.
- **Model Parameters:** 100 decision trees.
- **Data Splitting:** 80% training and 20% testing.
- **Evaluation Metrics:** Accuracy, Precision, Recall and F1-score.
- **Output:** Predicts Malignant or Benign.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow
- Keras
- Google Colab
- Jupyter Notebook

## Author
Inbanila K

