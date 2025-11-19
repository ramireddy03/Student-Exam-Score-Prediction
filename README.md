
# Student Exam Score Prediction — README

## Project Overview
This project predicts student exam performance based on demographic and educational support features. It demonstrates a complete Machine Learning workflow including:

- Exploratory Data Analysis (EDA)  
- Data preprocessing (encoding + scaling)  
- Model training (Linear Regression & Random Forest)  
- Hyperparameter tuning  
- Model evaluation  
- Saving the trained model  
- Predicting new student scores  

The dataset used is Students Performance.

## Dataset Columns
Input Features (X):
- Gender  
- EthnicGroup  
- ParentEduc  
- LunchType  
- TestPrep  

Score Columns (used to create target):
- MathScore  
- ReadingScore  
- WritingScore  

Target:
average_score = (MathScore + ReadingScore + WritingScore) / 3

## Data Cleaning
- Dropped unnecessary index columns  
- Verified no missing values  
- Ensured categorical and numerical columns identified correctly

## Exploratory Data Analysis (EDA)
- Distributions of subject scores  
- Pairplots  
- Correlation heatmap  
- Summary stats

## Data Preprocessing
A Preprocessing Pipeline performs:
- OneHotEncoding on categorical features  
- StandardScaling on numerical features  

## Model Training
Trained:
- Linear Regression  
- Random Forest Regressor (best model)

## Model Evaluation
Before Tuning (RF):  
MAE: ~10.129  
RMSE: ~12.471  
R²: ~0.249  

After Tuning (RF):  
MAE: ~10.122  
RMSE: ~12.464  
R²: ~0.249  

## Saving the Model
Saved as: student_score_predictor.pkl

## Predicting New Inputs
Example format:
{
 "Gender": "female",
 "EthnicGroup": "group B",
 "ParentEduc": "bachelor's degree",
 "LunchType": "standard",
 "TestPrep": "none"
}

## How to Run
pip install pandas numpy matplotlib seaborn scikit-learn  
jupyter notebook

## Notes
- Larger dataset would improve accuracy  
- Try XGBoost/LightGBM  
