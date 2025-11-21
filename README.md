Diabetes Prediction Models – Decision Tree & Logistic Regression

This repository contains machine learning experiments focused on predicting diabetes using multiple independently analyzed datasets. Each dataset represents a different perspective on diabetes risk—ranging from lifestyle factors, medical symptoms, to physiological measurements.
The project demonstrates preprocessing, model training, evaluation, and visualization using scikit-learn.

Project Overview
The goal of this project is to compare how different types of health-related datasets influence the performance of two supervised learning models:
Decision Tree Classifier
Logistic Regression


The repository includes:
Jupyter Notebook scripts
Preprocessing pipelines
Model training & accuracy evaluation
ROC curve visualizations
Decision tree diagrams

Datasets Used
Three datasets were analyzed independently:
1. Health & Lifestyle Dataset
Contains both categorical and numerical health metrics such as:
Gender, ethnicity, income, education
BMI, cholesterol, glucose levels
Diet, physical activity, sleep, risk score
Performance:
Train Accuracy: 92.48%
Test Accuracy: 91.91%



3. Symptom-Based Diabetes Dataset
Includes clinically relevant symptom indicators:
Polyuria, Polydipsia, weight loss, weakness
Visual blurring, thrush, itching, irritability
Age (numeric)
Performance:
Train Accuracy: 92.31%
Test Accuracy: 92.31%



4. PIMA Diabetes Dataset
A widely used dataset containing:
Glucose, BMI, BloodPressure
Insulin, SkinThickness, Age
Pregnancies, DiabetesPedigreeFunction
Performance:
Train Accuracy: 77.20%
Test Accuracy: 77.27%



Machine Learning Pipeline
All datasets follow a consistent workflow:
1. Data Cleaning
Removing missing target values
Dropping unused fields
2. Feature Engineering
Identifying categorical vs numerical columns
OneHotEncoding categorical features
Scaling numerical features when needed
3. Model Training
Fitting Decision Tree and Logistic Regression models
Using train/test split (80/20)
4. Evaluation
Accuracy scores on training and test sets
ROC Curve & AUC
Interpreting decision tree visualizations
