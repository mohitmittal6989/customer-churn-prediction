# Customer Churn Prediction using Machine Learning
  
## Overview

This project predicts customer churn for a telecom company using Machine Learning. Customer churn refers to customers discontinuing a company's services. The goal of this project is to identify customers who are likely to churn based on their demographic information, account details, subscribed services, and billing information.

The project involves data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and evaluation using a Random Forest Classifier.

---

## Problem Statement

Telecom companies face significant revenue loss due to customer churn. Predicting churn in advance allows businesses to take proactive measures to improve customer retention and customer satisfaction.

The objective of this project is to build a machine learning model capable of predicting whether a customer will leave the company.

---

## Dataset Information

The dataset contains 7,043 customer records and 21 features.

### Features

* customerID
* gender
* SeniorCitizen
* Partner
* Dependents
* tenure
* PhoneService
* MultipleLines
* InternetService
* OnlineSecurity
* OnlineBackup
* DeviceProtection
* TechSupport
* StreamingTV
* StreamingMovies
* Contract
* PaperlessBilling
* PaymentMethod
* MonthlyCharges
* TotalCharges
* Churn

### Target Variable

**Churn**

* Yes → Customer leaves the company
* No → Customer stays with the company

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Data Preprocessing

The following preprocessing steps were performed:

### Handling Missing Values

The `TotalCharges` column was converted to numeric format and missing values were replaced with the median value.

```python
dataset['TotalCharges'] = pd.to_numeric(dataset['TotalCharges'], errors='coerce')
dataset['TotalCharges'] = dataset['TotalCharges'].fillna(dataset['TotalCharges'].median())
```

### Feature Selection

The `customerID` column was removed since it does not contribute to predicting customer churn.

```python
dataset.drop('customerID', axis=1, inplace=True)
```

### Encoding Categorical Variables

Categorical features were converted into numerical values using Label Encoding.

### Feature Scaling

Numerical features were standardized before model training.

---

## Exploratory Data Analysis

EDA was performed to understand the dataset and identify patterns related to customer churn.

Some of the analyses included:

* Churn distribution analysis
* Missing value detection
* Statistical summary of numerical features
* Feature distribution visualization

---

## Model Development

### Train-Test Split

The dataset was divided into training and testing sets using an 80:20 ratio.

### Machine Learning Algorithm

**Random Forest Classifier**

Random Forest was selected because it:

* Handles both numerical and categorical data effectively
* Reduces overfitting
* Provides strong classification performance
* Works well on structured datasets

---

## Results

The Random Forest Classifier achieved an accuracy of **79%** on the test dataset.

### Model Performance

| Metric   | Score |
| -------- | ----- |
| Accuracy | 79%   |

The model successfully learned customer behavior patterns and was able to predict customer churn with good accuracy.

---

## Machine Learning Workflow

```text
Dataset
   ↓
Data Cleaning
   ↓
Missing Value Handling
   ↓
Feature Encoding
   ↓
Feature Scaling
   ↓
Train-Test Split
   ↓
Random Forest Classifier
   ↓
Prediction
   ↓
Model Evaluation
```

---

## Project Structure

```text
customer-churn-prediction/
│
├── churn_analysis.ipynb
├── Telco-Customer-Churn.csv
├── README.md
└── requirements.txt
```

---

## Future Improvements

* Hyperparameter Tuning
* Cross Validation
* Feature Importance Analysis
* XGBoost Classifier
* LightGBM Classifier
* Streamlit Deployment
* Real-Time Churn Prediction Dashboard

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/customer-churn-prediction.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run `churn_analysis.ipynb`

---
## Author

Mohit Mittal

Aspiring Machine Learning Engineer | Data Science Enthusiast
