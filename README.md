# Loan Status Prediction

A machine learning project that predicts whether a loan application will be approved or rejected based on applicant details.  
This project demonstrates end to end implementation of a supervised classification problem using Python and scikit learn.

## Table of Contents
1. Overview
2. Problem Statement
3. Dataset Description
4. Features Used
5. Approach
6. Machine Learning Model
7. Evaluation Metrics
8. How to Run the Project
9. Results
10. Technologies Used
11. Future Improvements
12. Author

## Overview
Loan approval is a critical process for financial institutions.  
This project builds a machine learning model that predicts loan status using applicant information such as income, credit history, loan amount, and employment details.

The notebook covers data preprocessing, feature selection, model training, evaluation, and prediction.

## Problem Statement
Given customer and loan related attributes, predict whether a loan application will be approved or not.

The target variable represents the loan status:
Approved  
Not Approved

## Dataset Description
The dataset contains information about loan applicants.

Each row represents one loan application  
Each column represents an applicant or loan related feature  
The target column indicates loan approval status

## Features Used
Common features used in the model include:
1. Applicant income
2. Coapplicant income
3. Loan amount
4. Loan amount term
5. Credit history
6. Gender
7. Marital status
8. Education
9. Self employment status
10. Property area

Categorical features are encoded before training the model.

## Approach
1. Load and explore the dataset
2. Handle missing values
3. Encode categorical variables
4. Split data into training and testing sets
5. Train a classification model
6. Evaluate model performance
7. Predict loan status for new inputs

## Machine Learning Model
This project uses a supervised learning classification algorithm.

Logistic Regression is applied to learn patterns from applicant data and predict loan approval.

The model is chosen because:
1. It works well for binary classification
2. It is interpretable
3. It performs efficiently on structured tabular data

## Evaluation Metrics
Model performance is evaluated using:
1. Accuracy score
2. Training accuracy
3. Testing accuracy

These metrics help assess how well the model generalizes to unseen data.

## How to Run the Project
1. Clone the repository to your local machine
2. Ensure Python version 3.8 or higher is installed
3. Open the notebook using Jupyter Notebook or Jupyter Lab
4. Run all cells in sequence

## Results
The trained model successfully predicts loan approval status with reasonable accuracy.

Results may vary depending on data split and preprocessing choices.

## Technologies Used
1. Python
2. NumPy
3. Pandas
4. Scikit learn
5. Jupyter Notebook

## Future Improvements
1. Try advanced models such as Random Forest or XGBoost
2. Perform hyperparameter tuning
3. Use cross validation
4. Improve feature engineering
5. Handle class imbalance if present

## Author
Satyam Gajjar
