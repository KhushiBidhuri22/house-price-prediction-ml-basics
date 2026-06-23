# California Housing Price Prediction using Machine Learning and Neural Networks

## Overview

This project predicts housing prices using the California Housing Dataset. The goal was not only to build an accurate prediction model but also to implement and understand the core machine learning concepts taught in Andrew Ng's Machine Learning Specialization.

The project compares multiple approaches, ranging from traditional linear regression to neural networks, while exploring concepts such as feature engineering, feature scaling, overfitting, and regularization.

---

## Dataset

The project uses the California Housing Dataset from Scikit-Learn.

### Features

* MedInc (Median Income)
* HouseAge
* AveRooms
* AveBedrms
* Population
* AveOccup
* Latitude
* Longitude

### Target

* House Price

---

## Machine Learning Concepts Implemented

### 1. Train-Test Split

The dataset was divided into training and testing sets to evaluate how well the models generalize to unseen data.

### 2. Feature Scaling

StandardScaler was used to normalize feature values so that all features contribute equally during training.

### 3. Feature Engineering

A new feature was created:

* RoomsPerPerson = AveRooms / AveOccup

This demonstrates how domain knowledge can be used to create more meaningful inputs for machine learning models.

### 4. Multiple Linear Regression

Implemented Linear Regression as a baseline model to predict house prices using multiple input features.

### 5. Model Evaluation

The following metrics were used:

* Mean Squared Error (MSE)
* R² Score

These metrics help evaluate prediction quality and model performance.

### 6. Polynomial Regression

Polynomial features were generated to capture non-linear relationships between housing features and house prices.

### 7. Overfitting Analysis

Higher-degree polynomial models were tested and compared against training and testing performance to demonstrate overfitting.

### 8. Ridge Regression (Regularization)

Ridge Regression was implemented to reduce overfitting by penalizing large model coefficients.

### 9. Neural Networks

A feedforward neural network was built using TensorFlow and Keras.

Architecture:

Input Layer
→ Hidden Layer (16 neurons, ReLU)
→ Hidden Layer (8 neurons, ReLU)
→ Output Layer (1 neuron)

This demonstrates the transition from traditional machine learning models to deep learning models.

### 10. Forward Propagation

The neural network makes predictions through forward propagation:

Input Features
→ Hidden Layers
→ Output Prediction

### 11. Gradient Descent and Optimization

The neural network was trained using the Adam Optimizer, which is an advanced optimization algorithm based on gradient descent.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-Learn
* TensorFlow
* Jupyter Notebook

---

## Project Workflow

Data Collection
→ Data Preprocessing
→ Feature Engineering
→ Train-Test Split
→ Feature Scaling
→ Linear Regression
→ Polynomial Regression
→ Overfitting Analysis
→ Ridge Regression
→ Neural Network
→ Performance Evaluation

---

## Results

| Model                 | MSE         | R² Score    |
| --------------------- | ----------- | ----------- |
| Linear Regression     | Add Results | Add Results |
| Polynomial Regression | Add Results | Add Results |
| Ridge Regression      | Add Results | Add Results |
| Neural Network        | Add Results | Add Results |

---

## Key Learnings

Through this project I learned:

* Multiple Linear Regression
* Cost Functions
* Gradient Descent
* Feature Scaling
* Feature Engineering
* Polynomial Regression
* Overfitting and Underfitting
* Regularization
* Neural Networks
* Forward Propagation
* Model Evaluation using MSE and R²

---

## Future Improvements

* Hyperparameter Tuning
* Cross Validation
* Lasso Regression
* Decision Trees
* Random Forests
* Deep Neural Networks
* Model Deployment using Flask or Streamlit
