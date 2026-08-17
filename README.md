# 🏦 Loan Rejection Risk Assessment System

## 📌 Project Overview

This project predicts the **loan rejection risk** of a customer using the **K-Means Clustering** algorithm.

Instead of directly predicting loan approval or rejection, the model groups customers into clusters based on their financial characteristics and classifies them as:

- 🟢 Low Loan Rejection Risk
- 🟡 Medium Loan Rejection Risk
- 🔴 High Loan Rejection Risk

---

## 📊 Dataset

Dataset Used:

- SCFP2019.csv
## Dataset

The dataset (`SCFP2019.csv`) is used only for training the model in the notebook.

The Streamlit application uses the saved `model.joblib` and `scaler.joblib`, so the dataset is **not required** to run the interface.

Due to its size, the dataset is not included in this repository.


Features Used:

- AGE
- INCCAT (Income Category)
- NWCAT (Net Worth Category)
- ASSETCAT (Asset Category)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- K-Means Clustering
- Streamlit
- Joblib

---

## 🚀 How to Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

---

## 📈 Model Workflow

1. Data Cleaning
2. Feature Selection
3. Standard Scaling
4. K-Means Clustering
5. Customer Risk Classification
6. Streamlit User Interface

---

## 📌 Output

The application classifies customers into one of the following categories:

- 🟢 Low Loan Rejection Risk
- 🟡 Medium Loan Rejection Risk
- 🔴 High Loan Rejection Risk.
