# Assignment-6-Scikit-Learn-Regression
# Purpose
The purpose of this project is to demonstrate how machine learning regression models can be used to predict the progression of diabetes using medical data. The program uses the built-in diabetes dataset from the Scikit Learn library and applies multiple regression algorithms to determine which model performs best.
# Dataset
This project uses the diabetes dataset provided by Scikit Learn, which is included with the library and does not require downloading an external file. The dataset contains medical diagnostic variables for diabetes patients. Each record includes features such as body measurements and blood test results. The target variable represents a quantitative measure of disease progression one year after the baseline measurement.

The dataset contains:
- 442 samples
- 10 predictor variables (features)
- 1 target variable (disease progression)
# Class Design
The program is organized using a single class called DiabetesRegression. This class manages the dataset, machine learning models, training process, and evaluation of results.
# Class Attributes
The class contains several attributes used during the machine learning process:
- data – stores the diabetes dataset
- X – stores the feature variables
- y – stores the target variable
- X_train, X_test – training and testing feature datasets
- y_train, y_test – training and testing target values
- scaler – an instance of StandardScaler used to normalize feature values
- linear_model – Linear Regression model
- tree_model – Decision Tree Regression model
- knn_model – K-Nearest Neighbors Regression model
# Class Methods
- load_data()

Loads the diabetes dataset from Scikit Learn and separates the features and target variable.

- split_data()

Divides the dataset into training data (80%) and testing data (20%) using the standard machine learning workflow.

- train_models()

Trains the three regression models using the training dataset.

- evaluate_models()

Tests each model on the testing dataset and calculates performance metrics including:

- Mean Squared Error (MSE)

- R² Score

These metrics are printed so the models can be compared.
# Limitations
There are several limitations in this project:

- Only three regression algorithms were used.
- Model parameters were not tuned or optimized.
- The dataset is relatively small, which may limit predictive performance.
- The program does not include advanced techniques such as cross-validation or feature engineering.

Despite these limitations, the program demonstrates the basic workflow of building and evaluating machine learning regression models.
