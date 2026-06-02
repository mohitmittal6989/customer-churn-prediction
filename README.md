# Customer Churn Prediction

## Overview

This project predicts customer churn for a telecom company using Machine Learning. The goal is to identify customers who are likely to leave the service so businesses can take proactive retention measures.

## Dataset

The project uses the Telco Customer Churn Dataset containing 7,043 customer records and 21 features.

### Features

* Customer Demographics

  * gender
  * SeniorCitizen
  * Partner
  * Dependents

* Account Information

  * tenure
  * Contract
  * PaperlessBilling
  * PaymentMethod

* Services Subscribed

  * PhoneService
  * MultipleLines
  * InternetService
  * OnlineSecurity
  * OnlineBackup
  * DeviceProtection
  * TechSupport
  * StreamingTV
  * StreamingMovies

* Billing Information

  * MonthlyCharges
  * TotalCharges

### Target Variable

* Churn (Yes/No)

## Project Workflow

1. Data Cleaning
2. Missing Value Handling
3. Feature Encoding
4. Feature Scaling
5. Train-Test Split
6. Model Training
7. Model Evaluation

## Data Preprocessing

* Converted `TotalCharges` to numeric format
* Replaced missing values using median imputation
* Removed `customerID`
* Encoded categorical features
* Applied feature scaling

## Machine Learning Model

**Random Forest Classifier**

## Evaluation Metrics

* Accuracy Score
* Confusion Matrix

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

## Project Structure

```text
Customer-Churn-Prediction/
│
├── churn_analysis.ipynb
├── Telco-Customer-Churn.csv
├── README.md
```

## Future Improvements

* Hyperparameter Tuning
* Cross Validation
* XGBoost
* LightGBM
* Model Deployment with Streamlit

## Author

Mohit Mittal
