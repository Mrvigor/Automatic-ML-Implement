# Automatic-ML-Implement

## Overview
This project is an automated machine learning model comparison framework designed for tabular datasets. The system allows users to load a dataset, select the target variable and predictor variables, preprocess the data, train multiple machine learning models, evaluate their performance, and automatically identify the best-performing model.

The framework supports both classification and regression tasks. It includes data loading, data inspection, column selection, missing-value handling, categorical encoding, feature scaling, model training, model evaluation, visualization, and result reporting. For classification tasks, the system compares models using metrics such as accuracy, precision, recall, F1-score, and ROC-AUC. For regression tasks, it uses metrics such as MAE, MSE, RMSE, and R².

The goal of this project is to create a reusable and extensible AutoML-style pipeline that simplifies model benchmarking and helps users quickly understand which machine learning method performs best for a given dataset.

## Requirements
- Python 3.12+
- Pandas
- matplotlib
- scikit-learn
- time
- numpy
- pprint
- pathlib
