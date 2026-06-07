# Heart Disease Prediction Using Logistic Regression

## Project Overview
This project predicts the likelihood of heart disease using patient health indicators and a Logistic Regression model. The workflow includes data preprocessing, exploratory data analysis (EDA), feature scaling, model training, and evaluation.

## Objective
To build a machine learning model that can assist in identifying patients at risk of heart disease based on clinical attributes.

## Dataset
The dataset contains patient health information such as:
- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate Achieved
- Exercise Induced Angina
- ST Depression
- Other clinical measurements

Target Variable:
- 0 = No Heart Disease
- 1 = Heart Disease

## Project Workflow

### 1. Data Loading
- Import dataset using Pandas.
- Inspect structure and data types.

### 2. Data Cleaning
- Check for missing values.
- Verify dataset consistency.

### 3. Exploratory Data Analysis
- Analyze target distribution.
- Generate summary statistics.
- Explore feature correlations.

### 4. Data Preparation
- Separate features and target.
- Split data into training and testing sets.
- Apply feature scaling where required.

### 5. Model Training
- Train a Logistic Regression classifier.

### 6. Model Evaluation
- Accuracy Score
- Confusion Matrix
- Classification Report

## Results
The Logistic Regression model achieved approximately 85% accuracy in predicting heart disease risk.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

heart-disease-prediction/
├── data/
├── notebooks/
├── results/
├── README.md
└── requirements.txt

## Future Improvements
- Random Forest Classifier
- XGBoost
- Hyperparameter Tuning
- Model Deployment using Streamlit

## Reference
This project implementation was inspired by the GeeksforGeeks tutorial:
https://www.geeksforgeeks.org/machine-learning/ml-heart-disease-prediction-using-logistic-regression/
