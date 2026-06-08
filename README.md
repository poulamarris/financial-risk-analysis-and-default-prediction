# Financial Risk Analysis and Default Prediction

## Project Overview

This project focuses on predicting corporate default risk using financial statement data. The objective is to develop a Financial Health Assessment Tool that can identify companies likely to become defaulters and support lenders, investors, and financial institutions in making informed risk-management decisions.

The project applies exploratory data analysis, feature selection, class balancing, and machine learning techniques to identify the key financial indicators associated with default risk and build predictive models for early warning and credit risk assessment.

---

## Project Background

This project was completed as part of the Post Graduate Program in Data Science and Business Analytics (PGDSBA).

The objective was to apply end-to-end machine learning techniques, including data preprocessing, feature selection, model development, performance optimization, and business interpretation, to solve a real-world financial risk assessment problem.

---

## Executive Summary

* Developed a machine learning-based Financial Health Assessment Tool using financial statement data from more than 4,000 companies.
* Performed data preprocessing, missing value treatment, feature selection, multicollinearity reduction, and class balancing.
* Applied SMOTE to address class imbalance and improve the model's ability to identify potential defaulters.
* Built and evaluated Logistic Regression and Random Forest models.
* Applied VIF analysis, ROC threshold optimization, Recursive Feature Elimination (RFE), and hyperparameter tuning.
* Selected Logistic Regression as the final model due to its superior Recall, which is critical for identifying companies at risk of default.
* Identified profitability, liquidity, leverage, and turnover-related financial ratios as the strongest indicators of financial distress.

---

## Business Problem

Financial institutions and investors face significant losses when financially distressed companies are not identified early.

Traditional financial analysis often relies on manual review and historical performance, making it difficult to detect complex patterns associated with default risk.

This project explores how machine learning can be used to predict corporate default risk and support proactive risk management decisions.

---

## Dataset

The dataset contains financial statement information from over 4,000 companies and includes:

* Profitability ratios
* Liquidity ratios
* Leverage ratios
* Efficiency and turnover ratios
* Capital structure indicators
* Income and expense-related measures

The target variable identifies whether a company is likely to become a defaulter.

---

## Methodology

The project followed the following workflow:

1. Data Cleaning and Preprocessing
2. Missing Value Treatment
3. Exploratory Data Analysis
4. Outlier Treatment
5. Feature Selection using Recursive Feature Elimination (RFE)
6. Multicollinearity Reduction using Variance Inflation Factor (VIF)
7. Class Balancing using SMOTE
8. Model Development
9. ROC Threshold Optimization
10. Hyperparameter Tuning
11. Model Evaluation and Comparison
12. Business Recommendations

---

## Why Recall Was Chosen

In this project, Recall was selected as the primary evaluation metric.

The objective is to identify companies that may become defaulters.

A False Negative occurs when a company that is likely to default is incorrectly classified as financially healthy. Such errors may expose lenders, investors, and financial institutions to significant financial losses.

Therefore, maximizing Recall is more important than maximizing overall Accuracy, making Recall the most appropriate metric for this business problem.

---

## Models Evaluated

The following machine learning models were developed and compared:

* Logistic Regression
* Logistic Regression with VIF Adjustment
* Logistic Regression with Optimal Threshold
* Random Forest
* Hyperparameter-Tuned Random Forest

---

## Results

The final Logistic Regression model was selected due to its higher Recall and its ability to better identify potential defaulters.

| Model                                         | Accuracy | Recall | Precision | F1 Score |
| --------------------------------------------- | -------- | ------ | --------- | -------- |
| Logistic Regression (VIF + Optimal Threshold) | 0.65     | 0.40   | 0.27      | 0.32     |
| Random Forest (Tuned)                         | 0.67     | 0.39   | 0.29      | 0.34     |

While Random Forest achieved slightly higher Accuracy, Logistic Regression was selected because Recall was prioritized for identifying financially distressed companies.

---

## Project Visualizations

### Handling Class Imbalance using SMOTE

SMOTE was applied to balance the training dataset and improve the model's ability to identify defaulting companies.

![SMOTE Balancing](images/smote_balancing.png)

### ROC Curve and Threshold Optimization

ROC analysis was used to determine an optimal classification threshold and improve the identification of potential defaulters.

![ROC Curve](images/roc_curve.png)

### Model Comparison and Final Selection

Multiple machine learning models were evaluated and compared across business-relevant metrics.

![Model Comparison](images/model_comparison.png)

### Key Financial Risk Indicators

The final Logistic Regression model identified the most influential financial variables associated with default risk.

![Key Predictors](images/key_predictors.png)

---

## Key Findings

* Profitability-related ratios were among the strongest predictors of financial distress.
* Turnover and operational efficiency measures significantly influenced default risk.
* Liquidity and leverage indicators played an important role in distinguishing defaulters from non-defaulters.
* Class balancing significantly improved the model's ability to identify potential defaulters.
* Threshold optimization improved Recall and supported better business decision-making.

---

## Business Recommendations

* Give higher weight to key financial indicators such as Profit After Tax and Total Assets, as defaulting companies consistently showed weaker values in these areas.
* Establish warning thresholds for extreme profitability, liquidity, and leverage ratios, such as very low profits, weak current ratio, or high debt-to-equity levels.
* Monitor companies with high debt-to-equity ratios closely, as high leverage was associated with lower future net worth.
* Develop predefined action protocols for companies flagged as high-risk by the model.
* Initiate further review of flagged companies by analyzing updated financials, discussing concerns with management, and considering adjustments to credit limits or terms.
* Maintain human oversight by having financial analysts review model-flagged companies, validate predictions, and provide business context before final decisions are made.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Logistic Regression
* Random Forest
* SMOTE
* Recursive Feature Elimination (RFE)
* Variance Inflation Factor (VIF)
* ROC Analysis
* GridSearchCV
* Machine Learning
* Predictive Analytics

---

## Repository Contents

* Finance_and_Risk_Analysis_Coded_Project.ipynb – Complete analysis, preprocessing, model development, and evaluation.
* Financial_Risk_Analysis_Report.pdf – Detailed business report including methodology, results, and recommendations.
* images/ – Key visualizations including SMOTE balancing, ROC analysis, model comparison, and key financial risk indicators.

---

## Future Enhancements

* Develop probability-based risk scoring models.
* Integrate macroeconomic indicators into the prediction framework.
* Build an interactive dashboard for financial analysts and credit-risk teams.
* Evaluate model performance using larger and more recent financial datasets.
* Explore advanced ensemble learning techniques such as XGBoost and LightGBM.
