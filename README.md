# Titanic Survival Prediction Project

## Overview
This project analyzes the Titanic dataset from Kaggle to predict passenger survival using Machine Learning. It covers the full ML pipeline:
- **Exploratory Data Analysis (EDA)**: Understanding features, missing values, and distributions.
- **Data Preparation**: Handling missing values, encoding categorical features, and feature engineering (e.g., extracting titles from names).
- **Modeling**: Training a Logistic Regression model.
- **Evaluation**: Accuracy (~81%), Classification Report, and Confusion Matrix.

The dataset includes features like Age, Sex, Pclass, Fare, etc., with the target being "Survived" (0 = No, 1 = Yes).

## Dataset
- **Source**: Kaggle Titanic Dataset (train.csv and test.csv included in this repo).
- **Size**: 891 rows (train), 418 rows (test).
- Key Features: PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked.

## Requirements
To run this project, install the following libraries:

pandas==2.0.3
numpy==1.25.2
matplotlib==3.7.1
seaborn==0.12.2
scikit-learn==1.3.0
textYou can install them via:
pip install -r requirements.txt
## How to Run
1. Clone the repository:
git clone https://github.com/yourusername/titanic-survival-prediction.git
 Navigate to the project folder:
cd titanic-survival-prediction
 Open the Jupyter Notebook:
jupyter notebook The_Titanic_Data.ipynb
 Run all cells to perform EDA, train the model, and evaluate results.

## Results
- **Model**: Logistic Regression.
- **Accuracy**: ~81% on validation set.
- **Classification Report**:
precision    recall  f1-score   support
0       0.82      0.89      0.85       110
1       0.80      0.68      0.73        69
accuracy                           0.81       179
 **Confusion Matrix**:
[[98 12]
[22 47]]
 Key Insights: Females and higher-class passengers had higher survival rates. Features like Age and Fare are important predictors.

## Limitations and Improvements
- Missing values in Cabin and Age were imputed; advanced imputation (e.g., KNN) could improve.
- Try other models like Random Forest or XGBoost for better accuracy.
- Hyperparameter tuning with GridSearchCV.

## License
This project is licensed under the MIT License.
