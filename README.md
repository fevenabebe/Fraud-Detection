# Fraud Detection Using Machine Learning and Explainable AI

## Project Overview

This project focuses on developing machine learning models for fraud detection using two real-world datasets:

1. **Fraud_Data.csv** - E-commerce transaction fraud detection dataset with user, transaction, device, and geographical information.
2. **creditcard.csv** - Credit card transaction dataset containing anonymized transaction features.

The project covers the complete machine learning pipeline, including data analysis, preprocessing, feature engineering, model training, evaluation, and model explainability using SHAP.

The goal is to build accurate fraud detection models while understanding the factors that influence model predictions.

---

# Project Structure
fraud-detection/

├── data/
│ ├── raw/ # Original datasets
│ └── processed/ # Cleaned and feature-engineered datasets
│
├── notebooks/
│ ├── 01_eda_fraud_data.ipynb
│ ├── 02_eda_creditcard.ipynb
│ ├── 03_feature_engineering.ipynb
│ ├── 04_model_training_fraud.ipynb
│ ├── 05_model_training_creditcard.ipynb
│ ├── 06_shap_fraud.ipynb
│ └── 07_shap_creditcard.ipynb
│
├── models/
│ ├── fraud_random_forest.pkl
│ ├── fraud_preprocessor.pkl
│ ├── creditcard_random_forest.pkl
│ └── creditcard_scaler.pkl
│
├── src/
│
├── tests/
│
├── requirements.txt
├── README.md
└── .gitignore


---

# Tasks Completed

## Task 1 - Data Analysis and Preprocessing

### Data Cleaning

Performed:

- Missing value analysis
- Duplicate removal
- Data type correction
- Dataset validation

### Exploratory Data Analysis

Performed:

- Univariate analysis of important variables
- Feature-target relationship analysis
- Fraud class imbalance analysis

Example class distribution:

### Fraud_Data

| Class | Percentage |
|------|------------|
| Non-Fraud (0) | 99.83% |
| Fraud (1) | 0.17% |

### Credit Card Dataset

The dataset was highly imbalanced, requiring special handling during training.

---

## Geolocation Integration

For Fraud_Data:

- Converted IP addresses into integer format.
- Performed range-based lookup using IP address ranges.
- Added country information to transactions.
- Analyzed fraud patterns by geographical location.

---

## Feature Engineering

Created additional fraud-related features:

### Time Features

- `hour_of_day`
- `day_of_week`
- `time_since_signup`

### Transaction Behavior Features

- `transaction_frequency`
- `device_transaction_count`

These features capture user behavior patterns associated with fraudulent activities.

---

## Data Transformation

Applied:

### Numerical Features

- StandardScaler normalization

### Categorical Features

- One-hot encoding

---

## Handling Class Imbalance

Applied:

- SMOTE oversampling

SMOTE was applied only to the training data to avoid data leakage.

Reason:

Fraud datasets contain very few fraudulent transactions compared to legitimate transactions. SMOTE improves model learning by creating synthetic minority examples.

---

# Task 2 - Model Building and Training

Two classification approaches were implemented:

## Baseline Model

### Logistic Regression

Used as an interpretable baseline model.

Evaluation metrics:

- AUC-PR
- F1-score
- Confusion Matrix

---

## Ensemble Model

### Random Forest Classifier

Used because it can capture complex non-linear relationships and provides built-in feature importance.

Evaluation metrics:

- AUC-PR
- F1-score
- Confusion Matrix

---

# Model Results

## Fraud_Data Dataset

| Model | AUC-PR | F1 Score |
|---|---|---|
| Logistic Regression | 0.6575 | 0.6689 |
| Random Forest | 0.7137 | 0.6250 |

Random Forest was selected for explainability because it provides better ranking performance and supports SHAP analysis.

---

## Credit Card Dataset

| Model | AUC-PR | F1 Score |
|---|---|---|
| Logistic Regression | 0.6750 | 0.1000 |
| Random Forest | 0.7801 | 0.6638 |

Random Forest was selected as the final model because it significantly outperformed the baseline model.

---

# Task 3 - Model Explainability

SHAP (SHapley Additive exPlanations) was used to interpret Random Forest predictions.

The analysis included:

- Built-in feature importance
- SHAP summary plots
- SHAP global importance
- Individual prediction explanations

---

# Key Findings

## Fraud_Data

Important fraud indicators:

1. `device_transaction_count`
2. `time_since_signup`
3. Transaction timing features
4. Country information
5. Browser and transaction source

Interpretation:

- Multiple transactions from the same device increase fraud risk.
- Newly created accounts performing transactions require additional attention.

---

## Credit Card Fraud

Important fraud indicators:

1. `V14`
2. `V12`
3. `V4`
4. `V3`
5. `V10`

These anonymized transaction features showed the strongest contribution to fraud predictions.

---

# Business Recommendations

## 1. Monitor High Device Activity

Transactions from devices with unusually high transaction frequency should receive additional verification.

## 2. Increase Verification for New Accounts

Transactions occurring shortly after signup should receive higher fraud risk scores.

## 3. Use Adaptive Fraud Scoring

Combine machine learning predictions with additional verification steps instead of relying only on fixed rules.

---

# Technologies Used

## Programming

- Python

## Data Processing

- Pandas
- NumPy

## Machine Learning

- Scikit-learn
- Imbalanced-learn

## Explainability

- SHAP

## Visualization

- Matplotlib
- Seaborn

---

# Installation

Clone the repository:

```bash
git clone <repository-url>

Create a virtual environment:

python -m venv venv

Activate environment:

Windows:

venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt
Running the Project

Open Jupyter Notebook:

jupyter notebook

Run notebooks in order:

Data analysis and preprocessing
Feature engineering
Model training
SHAP explainability
Future Improvements

Possible improvements:

Hyperparameter optimization using advanced search methods
Threshold tuning for better fraud recall
Real-time fraud detection API deployment
Improved handling of high-cardinality features
Model monitoring and drift detection
Author

Feven Abebe