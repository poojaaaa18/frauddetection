# 💳 Fraud Detection System (End-to-End ML Project)

An end-to-end Machine Learning pipeline for detecting fraudulent financial transactions using synthetic but realistic data.

This project simulates a real-world fintech fraud detection system — covering data generation, feature engineering, modeling, evaluation, explainability, and deployment design.

---

## 📌 Problem Statement

Fraud detection is a highly imbalanced binary classification problem where:

- Fraud cases typically represent <5% of transactions
- False negatives (missed fraud) are costly
- Real-time detection is required
- Model decisions must be explainable

The objective is to build a scalable, interpretable ML system that predicts whether a transaction is fraudulent.

---

## 🏗️ Project Architecture

1. Synthetic Data Generation  
2. Fraud Pattern Injection  
3. Feature Engineering  
4. Model Training  
5. Model Evaluation  
6. Model Explainability (SHAP)  
7. Deployment Design  

---

## 📊 Dataset Generation

Since real financial data is confidential, synthetic data was generated to simulate real-world behavior.

### Users
- 2000 users
- Home country & city
- Preferred payment method
- Spending behavior (log-normal distribution)

### Merchants
- 300 merchants
- Category (grocery, electronics, travel, etc.)
- Risk score (domain-informed)

### Transactions
- 15,000 transactions
- Timestamped interactions
- Fraud rate ≈ 3%

---

## 🚨 Fraud Injection Logic

Fraud probability increases when:

- Transaction amount significantly exceeds user's average spend
- Cross-country transaction occurs
- Merchant belongs to high-risk category
- Shared device usage (simulating fraud rings)

This creates realistic behavioral fraud signals instead of random labeling.

---

## 🛠️ Feature Engineering

Raw transactional data was transformed into behavioral risk features:

- Amount deviation ratio  
- Country mismatch flag  
- Merchant risk score  
- Payment method encoding  
- Behavioral anomaly indicators  
- Transaction frequency features  

Care was taken to prevent data leakage.

---

## 🤖 Model Development

### Model Used:
- Random Forest Classifier

### Why Random Forest?
- Handles nonlinear relationships
- Robust to noise
- Effective on structured/tabular data
- Provides feature importance

### Train-Test Strategy:
- Stratified split (to preserve class imbalance)

---

## 📈 Model Evaluation

Since the dataset is imbalanced, accuracy is not reliable.

Evaluation metrics used:

- Confusion Matrix
- Precision
- Recall
- F1 Score
- ROC-AUC
- Precision-Recall Curve

### Key Focus:
Recall (minimizing false negatives)

---

## 🔍 Model Explainability

SHAP (SHapley Additive exPlanations) was used to:

- Identify global feature importance
- Explain individual fraud predictions
- Ensure transparency and auditability

Top fraud drivers typically include:
- Amount deviation
- Country mismatch
- Merchant risk score

---

## 🚀 Deployment Design (Production-Ready Concept)

In a real-world system:

1. Transaction occurs
2. Feature engineering service generates real-time features
3. Model API returns fraud probability
4. If probability > threshold:
   - Trigger OTP verification
   - Block transaction
   - Send for manual review

### Scalable Architecture:
- FastAPI for model serving
- Kafka for streaming transactions
- Feature Store for real-time features
- Monitoring for concept drift

---

## ⚙️ Tech Stack

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib / Seaborn
- SHAP

---

## 📌 Future Improvements

- Gradient Boosting (XGBoost / LightGBM)
- Cost-sensitive learning
- SMOTE for imbalance handling
- Graph-based fraud detection
- Sequence modeling (LSTM)
- Concept drift monitoring
- Real-time streaming pipeline

---

