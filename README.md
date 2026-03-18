# 💰 Loan Approval Prediction using Machine Learning

## 📌 Overview

This project predicts whether a loan application will be approved or rejected using machine learning techniques. It uses a Logistic Regression model trained on applicant data such as income, credit history, and employment status.

---

## 🎯 Problem Statement

Financial institutions receive numerous loan applications, making manual evaluation time-consuming and error-prone. This project aims to automate the loan approval process using data-driven machine learning techniques.

---

## 📊 Dataset

The dataset includes:

* Applicant details (Gender, Married, Dependents)
* Financial information (Income, Loan Amount)
* Credit history
* Loan status (Approved / Not Approved)

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn

---

## ⚙️ Methodology

* Data cleaning (handling missing values)
* Encoding categorical variables using LabelEncoder
* Feature scaling using StandardScaler
* Train-test split
* Model training using Logistic Regression

---

## 🧠 Model Used

* Logistic Regression

---

## 📈 Evaluation Metrics

* Accuracy Score
* Confusion Matrix

---

## 🚀 How to Run

1. Install dependencies:

```id="k8x3pt"
pip install pandas numpy scikit-learn
```

2. Run the script:

```id="v4d7lm"
python loan_prediction.py
```

3. Output:

* Model accuracy
* Confusion matrix

---

## 📁 Project Structure

```id="x9b2rk"
loan-prediction-ml/
 ├── data/
 ├── src/
 │   └── loan_prediction.py
 ├── README.md
```

---

## 🔮 Future Improvements

* Use advanced models (Random Forest, XGBoost)
* Hyperparameter tuning
* Build web interface for predictions
* Deploy using Flask/Streamlit

---
