# 🚢 Titanic Survival Prediction using Logistic Regression

## 📌 Project Overview
This project focuses on predicting passenger survival on the Titanic using a **Logistic Regression** classification model. The goal is to analyze passenger data, identify survival patterns, and build a machine learning model that accurately predicts whether a passenger survived or not.

---

## 🎯 Objectives
- Clean and preprocess Titanic passenger data
- Perform exploratory data analysis (EDA)
- Apply feature engineering techniques
- Train a Logistic Regression classification model
- Evaluate model performance using classification metrics

---

## 🗂️ Dataset Description
The dataset contains demographic and travel-related information of Titanic passengers, including:

- Passenger Class (Pclass)
- Sex
- Age
- SibSp (Siblings/Spouses aboard)
- Parch (Parents/Children aboard)
- Fare
- Embarked
- Target variable: **Survived** (0 = No, 1 = Yes)

---

## 🧹 Data Preprocessing & Exploratory Data Analysis
The following steps were performed:

- Loaded and inspected the dataset
- Removed irrelevant columns such as Passenger ID and Name
- Handled missing values (Age, Embarked)
- Converted categorical variables into numerical format
- Performed statistical analysis on survival rates
- Visualized relationships between survival and features such as:
  - Gender
  - Passenger Class
  - Age distribution
  - Fare distribution

---

## 🤖 Machine Learning Model
### Model Used
- **Logistic Regression**

### Feature Engineering
- Encoded categorical variables (Sex, Embarked)
- Scaled numerical features
- Split the dataset into training and testing sets

---

## 📊 Model Evaluation
The model was evaluated using the following metrics:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix
- Classification Report

These metrics help measure the effectiveness of the classification model and its ability to predict survival outcomes.

---

## 🧠 Key Insights
- Gender and passenger class significantly influence survival probability
- Logistic Regression performs well for binary classification problems
- Feature scaling improves model stability and performance

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---
