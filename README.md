# Customer Churn Prediction

## Project Overview

Customer churn refers to customers discontinuing a company’s services. Predicting churn is a critical business task, particularly in banking and subscription-based industries, where retaining existing customers is more cost-effective than acquiring new ones.

This project applies data analysis and machine learning techniques to predict customer churn using demographic, financial, and behavioral attributes.

---

## Dataset Description

The dataset contains customer information with the following features:

- CreditScore – Customer’s credit score
- Geography – Country of residence
- Gender – Male or Female
- Age – Customer age
- Tenure – Number of years with the bank
- Balance – Account balance
- NumOfProducts – Number of bank products used
- HasCrCard – Credit card ownership (0/1)
- IsActiveMember – Activity status (0/1)
- EstimatedSalary – Estimated annual salary
- Exited (Target) – Customer churn status (1 = churned, 0 = retained)

---

## Project Workflow

### 1. Data Loading and Exploration

- Load and inspect the dataset using Pandas
- Analyze data types, missing values, and distributions
- Identify numerical and categorical features

### 2. Data Preprocessing

- Encode categorical variables using one-hot encoding
- Scale numerical features using standardization
- Split data into training and testing sets

### 3. Exploratory Data Analysis

- Analyze churn distribution
- Study relationships between features and churn
- Examine correlations and class imbalance

### 4. Model Building

The following models are trained and compared:

- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- AdaBoost
- Gradient Boosting
- XGBoost (selected)

Model training includes:

- Feature scaling
- Hyperparameter tuning
- Training on the processed dataset

### 5. Model Evaluation

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

---

## Results

Models were compared using 5-fold cross-validation on the training data, and **XGBoost** was selected. Results on the 2,000 customers in the test set:

| Model | Accuracy | Precision (Churn) | Recall (Churn) | F1-score (Churn) | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 78.2% | 46.2% | 71.5% | 0.561 | 0.839 |
| XGBoost (threshold 0.50) | 85.4% | 64.8% | 54.9% | 0.594 | 0.853 |
| **XGBoost (threshold 0.30)** | **80.1%** | **49.3%** | **72.8%** | **0.588** | **0.853** |

With the lower threshold, the model catches 284 of the 390 customers who left. About half of the customers it flags would have stayed anyway, so the threshold should be set by weighing the cost of a retention offer against the cost of losing a customer.

The strongest predictors are number of products and age, followed by balance, geography, and active membership.

---

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn, imbalanced-learn, and XGBoost
- Jupyter Notebook
