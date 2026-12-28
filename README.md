# Credit Card Default Prediction & Risk Analytics

## Project Overview

This project focuses on predicting whether a credit card customer is likely to default on their next month's payment using Machine Learning.

Financial institutions face significant risks when customers fail to make their credit card payments. The objective of this project is to analyze customer financial behavior, identify patterns associated with payment defaults, and develop predictive models that can help financial institutions better understand and manage credit risk.

The project follows an end-to-end Data Science workflow, including Exploratory Data Analysis (EDA), SQL analysis, feature engineering, model development, evaluation, and business insights.

## Business Problem

A bank wants to identify customers who are more likely to default on their upcoming credit card payments.

By analyzing customer demographics, credit limits, repayment history, bill statements, and previous payments, we aim to:

- Identify patterns associated with credit card defaults.
- Understand the relationship between repayment behavior and default risk.
- Build Machine Learning models to predict potential defaults.
- Evaluate models using appropriate classification metrics.
- Generate actionable insights for financial risk management.

## Dataset

**Dataset:** Default of Credit Card Clients

**Source:** Kaggle / UCI Machine Learning Repository

- Total records: 30,000
- Predictor features: 23
- Target variable: `default.payment.next.month`

**Target variable:**
- `0` – Customer does not default.
- `1` – Customer defaults on the next month's payment.

### Features

The dataset includes:

- Customer demographics: Age, Gender, Education, Marriage.
- Credit information: Credit limit.
- Repayment history: Payment status over the previous six months.
- Bill statements: Monthly bill amounts.
- Previous payments: Payment amounts over the previous six months.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite / SQL
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Workflow

### 1. Data Cleaning and Understanding
- Dataset structure and dimensions.
- Data types and statistical summaries.
- Missing-value analysis.
- Duplicate-value analysis.
- Target variable distribution.

### 2. Exploratory Data Analysis (EDA)
- Distribution of customer demographics.
- Credit limit analysis.
- Repayment status analysis.
- Bill statement and previous payment analysis.
- Default rates across customer segments.
- Correlation analysis.

### 3. SQL Analysis
Performed SQL queries to investigate:
- Overall default rates.
- Default rates by repayment status.
- Customer segmentation by credit limit.
- Customer-level risk patterns.

### 4. Feature Engineering
Created additional features to capture customer financial behavior:

- Number of months with delayed payments.
- Maximum repayment status.
- Average bill amount.
- Average previous payment.
- Total previous payments.
- Payment-to-bill ratio.

### 5. Machine Learning Models

Developed and compared multiple classification algorithms:

- Logistic Regression
- Random Forest Classifier
- HistGradientBoosting Classifier

### 6. Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Brier Score
- Confusion Matrix

Also performed decision-threshold analysis to understand the trade-off between precision and recall.

### 7. Model Explainability and Risk Analysis

- Permutation feature importance.
- Predicted default probability analysis.
- Customer risk segmentation.
- Probability calibration.
- Fairness evaluation across customer groups.

## Business Insights

The analysis aims to identify:

- How repayment history relates to future default risk.
- Whether credit limits are associated with different default rates.
- How previous payment behavior can help identify higher-risk accounts.
- Which features contribute most to model predictions.
- How probability-based risk segmentation can support proactive customer outreach.

*Final insights and numerical findings should be added after executing the notebook.*

## Repository Structure

```text
Credit-Card-Default-Risk-Analytics/
│
├── notebooks/
│   └── Credit_Card_Default_Risk_Analytics.ipynb
│
├── sql/
│   └── business_analysis.sql
│
├── README.md
│
└── requirements.txt
```

## How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Credit-Card-Default-Risk-Analytics
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Run the notebook cells sequentially.

## Key Learning Outcomes

Through this project, I explored:

- End-to-end Machine Learning workflows.
- Exploratory Data Analysis and statistical interpretation.
- SQL-based business analysis.
- Feature engineering for financial datasets.
- Classification algorithms and model comparison.
- Model evaluation and threshold optimization.
- Model explainability and responsible AI considerations.
- Translating Machine Learning results into business insights.

## Limitations

- The dataset represents historical customers from Taiwan and may not generalize to other markets.
- Model predictions do not establish causal relationships.
- Real-world credit decisions require additional validation, fairness assessments, regulatory compliance, and human oversight.
- Cost assumptions used in the notebook are illustrative.

## References

- [Kaggle Dataset – Default of Credit Card Clients](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default%2Bcredit%2Bcard%2Bclients)

---

**Author:** Kavya

**Project Domain:** Data Science | Machine Learning | Financial Risk Analytics
