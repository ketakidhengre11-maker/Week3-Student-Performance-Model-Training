# Week 3 – Student Performance Model Training

## Project Overview
This project focuses on training and evaluating two machine learning regression models using Python and Scikit-learn. The aim is to predict students' examination scores based on different factors such as study hours, attendance, previous scores, sleep hours, and other student-related information.

## Dataset
The project uses the **Student Performance Factors.csv** dataset.

- Total records: 6,607
- Total columns: 20
- Target variable: `Exam_Score`
- Input features: 19

## Data Preprocessing
The following preprocessing steps were performed:

- Separated input features and target variable.
- Split the dataset into 80% training data and 20% testing data.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using most frequent value imputation.
- Applied One-Hot Encoding to categorical features.
- Applied StandardScaler to numerical features.
- Used a preprocessing pipeline to fit transformations on training data and apply them to testing data.

After preprocessing, the training dataset contained 5,285 records and the testing dataset contained 1,322 records, with 40 processed features.

## Models Implemented

**1. Linear Regression**

Used to predict examination scores by learning the relationship between input features and the target variable.

**2. Decision Tree Regressor**

Used to predict examination scores by learning decision-based patterns from the training data.

## Model Evaluation

Both models were evaluated using RMSE and R² score.

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 1.8044 | 0.7696 |
| Decision Tree Regressor | 
