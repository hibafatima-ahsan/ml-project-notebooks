# 💳 Credit Card Fraud Detection

A Machine Learning project that detects fraudulent credit card transactions using **Logistic Regression** and the **Kaggle Credit Card Fraud Detection dataset**.

---

## 📌 Project Overview

Credit card fraud detection is a binary classification problem where the objective is to classify each transaction as either:

- Legitimate Transaction (Class = 0)
- Fraudulent Transaction (Class = 1)

This project demonstrates the complete machine learning workflow including:

- Data Exploration
- Data Preprocessing
- Feature Scaling
- Model Training
- Model Evaluation
- ROC Curve Analysis
- Model Saving using Joblib

---

## 📂 Project Structure

```
credit-card-fraud-detection/
│
├── data/
│   └── creditcard.csv
│
├── models/
│   └── logistic_regression_model.pkl
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_logistic_regression.ipynb
│   └── 04_model_evaluation.ipynb
│
├── output/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

---

## 📊 Model Evaluation

The project evaluates the model using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- ROC Curve
- ROC-AUC Score

---

## 💾 Saved Model

The trained Logistic Regression model is stored in:

```
models/logistic_regression_model.pkl
```

It can be loaded without retraining using Joblib.

---

## 🚀 Future Improvements

- Apply SMOTE for class balancing.
- Train Random Forest and XGBoost models.
- Perform hyperparameter tuning.
- Deploy using Streamlit.
- Build a real-time fraud detection system.

---

## 📚 Dataset

Credit Card Fraud Detection Dataset from Kaggle.