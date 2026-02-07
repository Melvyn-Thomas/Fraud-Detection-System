# Fraud Detection System

A machine learning project that classifies **financial transactions as Fraudulent or Legitimate** using a Random Forest model with strong emphasis on **data preprocessing, feature engineering, and handling class imbalance**.  

This project focuses on building a practical, real-world fraud detection pipeline rather than just achieving high accuracy.  

---

## 📌 Problem Statement  

Financial fraud leads to massive monetary losses every year. Manual detection is slow, inconsistent, and not scalable.  

The goal of this project is to build an automated system that learns from historical transaction data and predicts whether a new transaction is fraudulent based on transaction patterns and balance behavior.  

---

## 🧠 Concepts Covered  

- Data Cleaning & Preprocessing  
- Feature Engineering  
- Handling Class Imbalance  
- Stratified Train-Test Split  
- Ensemble Learning (Random Forest)  
- Classification Metrics (Precision, Recall, F1, ROC-AUC)  
- Feature Importance Analysis  

---

## 📊 Dataset  

> **Dataset Link:**  
> *https://drive.usercontent.google.com/download?id=1VNpyNkGxHdskfdTNRSjjyNa5qC9u0JyV&export=download&authuser=0*  

The dataset contains millions of financial transactions with key attributes related to transaction amount and account balances of both sender and receiver.  

### Key Features Used  

| Feature | Description |
|------|-----------|
| `amount` | Transaction amount |
| `oldbalanceOrg` | Sender balance before transaction |
| `newbalanceOrig` | Sender balance after transaction |
| `oldbalanceDest` | Receiver balance before transaction |
| `newbalanceDest` | Receiver balance after transaction |
| `type` | Transaction type (CASH_OUT, TRANSFER, etc.) |

---

## ⚙️ Feature Engineering  

Two important derived features were created to detect inconsistencies in balance changes:  

- `balance_diff_orig = oldbalanceOrg - newbalanceOrig - amount`  
- `balance_diff_dest = oldbalanceDest - newbalanceDest + amount`  

Large discrepancies in these values often indicate fraudulent behavior and significantly improved model performance.  

---

## 🤖 Model Used  

A **Random Forest Classifier** was trained with:  

- 50 trees  
- Maximum depth of 10  
- Class-balanced weighting to handle severe data imbalance  

---

## 📈 Model Performance  

The model was evaluated using classification metrics and achieved:  

- **ROC-AUC Score: 0.997**  

This indicates strong ability to distinguish between fraudulent and legitimate transactions.  

---

## ▶️ How to Run the Project  

1. Download the dataset and place it in the project folder  
2. Open `Fraud Detection System.ipynb`  
3. Run all cells sequentially  

---

## 🔮 Future Improvements  

- Experiment with XGBoost / Gradient Boosting  
- Apply SMOTE for better class balancing  
- Deploy as a web app using Flask or FastAPI  