# Predict Student Performance

## Overview
This project focuses on predicting student academic performance using regression-based machine learning techniques. The objective is to analyze student-related data and build predictive models that estimate student performance scores.

## Dataset
**Filename:** `StudentPerformance.csv`

**Description:**  
The dataset contains student attributes. It includes both numerical and categorical variables used to predict a continuous student performance score.

## Project Structure
The notebook follows these main steps:

### 1. Data Loading
- Load the dataset using Pandas
- Inspect dataset structure, features, and target variable

### 2. Exploratory Data Analysis
- Summary statistics
- Data visualization to understand feature distributions and relationships
- Identification of patterns related to student performance

### 3. Data Preprocessing
- Encoding categorical variables
- Feature scaling
- Preparing features and target variable
- Train/test split

### 4. Regression Models
The following regression models are trained and evaluated:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor

### 5. Model Evaluation
Models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Results
The notebook compares the performance of different regression models to identify the most effective approach for predicting student academic performance.