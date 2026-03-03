# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

This project focuses on detecting **fraudulent credit card transactions** using Machine Learning techniques. Financial fraud detection is a critical real-world problem due to the massive growth of digital payments and online transactions.

The dataset contains anonymized transaction features, and the goal is to build a reliable classification model capable of identifying fraudulent activities while minimizing false negatives.

Since fraud transactions are extremely rare, special attention is given to handling **highly imbalanced data**.

---

## 🎯 Problem Statement

Predict whether a credit card transaction is:

* **0 = Legitimate Transaction**
* **1 = Fraudulent Transaction**

based on transaction behavior patterns.

---

## 📊 Dataset Description

**Dataset:** Credit Card Fraud Detection Dataset

The dataset contains transactions made by European cardholders over two days in September 2013.

Features are transformed using **Principal Component Analysis (PCA)** to maintain confidentiality.

📎 Dataset Source:
[https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

---

## 🧾 Attribute Information

### Dataset Features

1. Time – Seconds elapsed between transactions
2. Amount – Transaction amount
3. V1 – V28 – PCA transformed numerical features
4. Class – Target Variable

### Target Variable

* `0` → Non-Fraud
* `1` → Fraud

Total Features: **30**

---

## 📈 Dataset Insights

* Highly imbalanced dataset
* Fraud transactions ≈ **0.17%**
* No missing values
* PCA-transformed confidential features
* Accuracy alone is misleading
* Precision–Recall metrics preferred
* Fraud transactions show distinct behavioral patterns
* Class imbalance handled using weighted learning methods

---

## ⚙️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🔄 Machine Learning Pipeline

1. Data Loading & Inspection
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Scaling
5. Handling Imbalanced Dataset
6. Train-Test Split (Stratified Sampling)
7. Model Training

   * Decision Tree Classifier
   * Random Forest Classifier
   * Histogram Gradient Boosting Classifier
8. Cross Validation
9. Hyperparameter Tuning using RandomizedSearchCV
10. Model Evaluation

---

## 📊 Evaluation Metrics

Due to severe class imbalance, evaluation focuses on fraud detection capability:

* Precision
* Recall
* F1 Score
* Confusion Matrix
* **PR-AUC (Primary Metric)**

PR-AUC is preferred because it evaluates performance effectively on imbalanced datasets.

---

## 📂 Project Structure

```
credit-card-fraud-detection/
│
├── data/
│   └── creditcard.csv
│
├── notebook/
│   └── credit_card_fraud_detection.ipynb
│
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository

```
git clone https://github.com/bala-ml/credit-card-fraud-detection.git
```

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Run the Notebook

Open Jupyter Notebook and execute all cells:

```
credit_card_fraud_detection.ipynb
```

---

## 💡 Future Improvements

* Apply SMOTE / Advanced Resampling Techniques
* Real-time Fraud Detection System
* Model Deployment using Flask/FastAPI
* Explainable AI using SHAP or LIME
* Deep Learning–based anomaly detection

---

## 👤 Author

**_Balaji I_**
🎯 Aspiring Machine Learning Engineer
📍 India

---

 *This project demonstrates practical application of Machine Learning in Financial Fraud Analytics and Risk Management.*

