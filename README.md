# 💳 Explainable Fraud Detection on Bank Payments

## 📌 Overview
Financial institutions face significant losses due to fraudulent transactions.  
This project implements a **machine learning–based fraud detection system** for bank payments with a strong emphasis on **explainability**, making the model suitable for use in regulated financial environments.

The objective is to maximize **fraud detection recall** while maintaining interpretability of model decisions.

---

## 🎯 Problem Statement
Build a system that:
- Accurately identifies fraudulent bank transactions  
- Handles extreme class imbalance in real-world financial data  
- Provides transparent and explainable predictions for compliance and audit purposes  

---

## 📂 Dataset
- Source: Public bank payment transaction dataset (Kaggle)
- Size: Millions of transaction records
- Target Variable: Fraud / Non-Fraud
- Features include transaction amount, account details, and behavioral indicators

---

## 🧪 Methodology
1. **Data Preprocessing**
   - Removed duplicates and handled missing values
   - Encoded categorical variables
   - Scaled numerical features where required

2. **Exploratory Data Analysis (EDA)**
   - Analyzed transaction distribution and fraud patterns
   - Identified highly imbalanced class distribution
   - Visualized feature relationships and risk indicators

3. **Model Development**
   - Trained Logistic Regression and Random Forest classifiers
   - Applied resampling techniques to address class imbalance
   - Tuned hyperparameters to improve fraud recall

---

## 📊 Evaluation Metrics
Models were evaluated using:
- Precision
- Recall (primary focus)
- F1-score
- ROC-AUC
- Confusion Matrix

---

## 🔍 Explainability
To ensure transparency in predictions:
- Used **feature importance** to identify key fraud drivers
- Interpreted how transaction attributes influenced model decisions
- Designed explanations suitable for regulatory review

---

## 🧠 Key Insights
- Fraudulent transactions are often associated with abnormal transaction amounts and unusual behavioral patterns
- Class imbalance significantly impacts model performance and must be handled carefully
- Explainable models increase trust and usability in financial systems

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## 🚀 How to Run
```bash
pip install -r requirements.txt
jupyter notebook
