# 💳 Credit Card Fraud Detection

A Machine Learning project that detects fraudulent credit card transactions using Logistic Regression.

This project demonstrates the complete workflow of a classification problem, from data exploration and preprocessing to model training and evaluation using Scikit-learn.

---

## 📌 Project Overview

Credit card fraud is a major challenge in the financial industry. The dataset used in this project is highly imbalanced, making fraud detection a real-world machine learning problem.

The goal of this project is to build a baseline classification model that can distinguish between legitimate and fraudulent transactions.

---

## 📂 Project Structure

```
credit-card-fraud-detection/
│
├── data/
│   └── creditcard.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_logistic_regression.ipynb
│   └── 04_model_evaluation.ipynb
│
├── models/
├── output/
├── src/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Dataset

This project uses the **Credit Card Fraud Detection Dataset** from Kaggle.

Due to GitHub's 100 MB file size limit, the dataset is not included in this repository.

Download it from Kaggle and place it in:

```
data/creditcard.csv
```

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📚 Project Workflow

### Notebook 1
- Load Dataset
- Explore Dataset
- Check Missing Values
- Dataset Information
- Class Distribution

### Notebook 2
- Data Preprocessing
- Feature Selection
- Train-Test Split
- Feature Scaling

### Notebook 3
- Logistic Regression
- Model Training
- Prediction

### Notebook 4
- Accuracy Score
- Classification Report
- Confusion Matrix
- ROC Curve
- AUC Score

---

## 📈 Model Performance

### Logistic Regression

| Metric | Value |
|---------|-------|
| Accuracy | 99.91% |
| AUC Score | 0.9605 |

Confusion Matrix

```
                Predicted
               Normal Fraud

Actual Normal 56851     13

Actual Fraud     36     62
```

---

## 🎯 Machine Learning Concepts Covered

- Exploratory Data Analysis (EDA)
- Feature Scaling
- Train-Test Split
- Logistic Regression
- Classification
- Confusion Matrix
- Precision
- Recall
- F1-Score
- ROC Curve
- AUC Score

---

## 🚀 Future Improvements

- Handle imbalanced data
- Decision Tree Classifier
- Random Forest Classifier
- Model Comparison
- Save trained model
- Deploy prediction application

---

## 👩‍💻 Author

**Hiba Fatima**

GitHub:
https://github.com/hibafatima-ahsan