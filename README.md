# Week4-Titanic-Model-Improvement
Titanic survival prediction using Decision Tree, GridSearchCV and feature importance analysis.
# Week 4 – Titanic Model Improvement and Presentation

## Project Overview
This project focuses on improving and evaluating a machine learning model using the Titanic dataset.

## Dataset
- Total Records: 891
- Total Columns: 15
- Target Variable: Survived

## Methods Used
1. Decision Tree Classifier (Baseline Model)
2. GridSearchCV for Hyperparameter Tuning
3. Feature Engineering using FamilySize
4. Feature Importance Analysis

## Model Performance

| Model | Accuracy |
|---|---:|
| Baseline Decision Tree | 82.12% |
| GridSearchCV | 79.89% |
| Decision Tree with FamilySize | 79.33% |

## Feature Importance
The most important features were:
- Sex_male: 31.66%
- Age: 26.70%
- Fare: 22.79%
- Pclass: 11.03%

## Conclusion
The baseline Decision Tree achieved the highest accuracy of 82.12%. GridSearchCV improved precision, while adding FamilySize did not improve overall accuracy.

## Google Colab Notebook
https://colab.research.google.com/drive/1jeno-Y35YlJfK-qb2g14XXYZ5U1zKHsN?usp=sharing
