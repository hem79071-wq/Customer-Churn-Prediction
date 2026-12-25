# Customer Churn Prediction

### Machine Learning | Classification | Logistic Regression

## Project Overview

Customer Churn Prediction is a Machine Learning project that analyzes customer data and predicts whether a customer is likely to leave a company.

The main objective is to help businesses identify customers who may stop using their services and take proactive retention actions.

## Problem Statement

Customer churn is a major challenge for businesses, especially in the telecommunications and subscription industries.

Identifying customers who are likely to leave helps companies improve customer retention, reduce revenue loss, and make data-driven decisions.

## Objectives

- Analyze customer data to identify churn patterns.
- Perform data preprocessing and exploratory data analysis.
- Build a baseline prediction model.
- Implement Logistic Regression for churn classification.
- Evaluate model performance using classification metrics.
- Compare baseline and Logistic Regression results.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for binary classification.

It predicts whether a customer will:
- Stay with the company (Not Churn)
- Leave the company (Churn)

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Train-Test Split
6. Baseline Model Development
7. Logistic Regression Model Training
8. Model Evaluation
9. Performance Comparison

## Model Performance

| Metric | Baseline | Logistic Regression |
|---|---:|---:|
| Accuracy | 69.38% | 75.63% |
| Precision | 0.00 | 0.625 |
| Recall | 0.00 | 0.510 |
 
Logistic Regression achieved better accuracy than the baseline model.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Project Structure

```text
Customer-Churn-Prediction/
│
├── README.md
├── Customer_Churn_Prediction.ipynb
├── dataset/
├── images/
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Churn-Prediction.git
```

Navigate to the project folder:

```bash
cd Customer-Churn-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook to explore the analysis and model.

## Business Applications

- Telecom companies
- Banking and financial services
- E-commerce platforms
- Subscription-based businesses
- Customer relationship management (CRM)

## Future Improvements

- Experiment with Random Forest and XGBoost.
- Improve churn recall through class imbalance handling.
- Perform hyperparameter tuning.
- Develop an interactive prediction dashboard.
- Deploy the model using Flask or Streamlit.

## Author

**Pooja S**

B.Tech – Artificial Intelligence and Data Science

GitHub: https://github.com/YOUR-USERNAME

LinkedIn: https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME/

---

*This project is developed for learning and demonstrating practical Machine Learning and customer analytics skills.*
