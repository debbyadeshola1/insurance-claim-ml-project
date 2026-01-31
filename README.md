# insurance-claim-ml-project
My first Machine Learning project which involves predicting if a building has an insurance claim
# 🏢 Insurance Claim Prediction using Machine Learning

## 📌 Project Overview

Insurance companies need to manage risk effectively. One key question is:

> **Will a building have at least one insurance claim during its insured period?**

In this project, I built a **machine learning classification model** to predict the **probability of an insurance claim** based on building characteristics.

This project follows a **full end-to-end data science workflow**, from data cleaning and exploration to model training and evaluation.

---

## 🎯 Objective

To predict whether a building will have **at least one insurance claim** during the insured period.

* **Target Variable:** `Claim`

  * `1` → Building has at least one claim
  * `0` → Building has no claim

* **Problem Type:** Binary Classification

---

## 📂 Dataset Description

The dataset contains information about insured buildings and their characteristics.

**Number of observations:** 7,160
**Number of features:** 13 (excluding target)

### Key Features

* `YearOfObservation` – Year the building was observed
* `Insured_Period` – Duration of insurance coverage
* `Residential` – Whether the building is residential
* `Building_Painted` – Whether the building is painted
* `Building_Fenced` – Whether the building is fenced
* `Garden` – Presence of a garden
* `Settlement` – Urban or rural location
* `Building Dimension` – Size of the building
* `Date_of_Occupancy` – Year the building was occupied
* `NumberOfWindows` – Number of windows
* `Geo_Code` – Geographic identifier
* `Building_Type` – Type of building

---

## 🧹 Data Cleaning & Preprocessing

Data preprocessing was a crucial step to improve model performance.

### Steps Taken:

* Handled **missing values** using median imputation for numerical features
* Converted invalid values (e.g. `'.'`) into numerical format
* Removed **non-predictive identifiers** such as `Customer Id` and `Geo Code`
* Converted categorical variables into numerical form using **one-hot encoding**
* Scaled numerical features using **StandardScaler** (for Logistic Regression)

These steps ensured the data was clean, consistent, and suitable for modeling.

---

## 📊 Exploratory Data Analysis (EDA)

EDA was performed to understand the data and uncover patterns.

### Key Insights:

* The dataset shows an **imbalance** between buildings with claims and without claims
* Residential status appears to influence claim occurrence
* Larger buildings tend to have a higher likelihood of claims

Visualizations such as bar charts and box plots were used to support these insights pandas profiling was also used to get it's statistical summary.

---

## 🤖 Modeling Approach

Two machine learning models were implemented and compared:

### 1️⃣ Logistic Regression

* Used as a **baseline model**
* Easy to interpret and explain
* Requires feature scaling

### 2️⃣ Random Forest Classifier

* Handles **non-linear relationships** effectively
* More robust to noise
* Performs automatic feature selection

---

## 📏 Model Evaluation

Models were evaluated using multiple metrics to ensure reliable performance.

### Evaluation Metrics Used:

* **Precision**
* **Recall**
* **F1-Score**
* **ROC–AUC Score**
* **Confusion Matrix**

ROC–AUC was particularly important due to potential class imbalance.

### Results Summary:

* Random Forest outperformed Logistic Regression
* Random Forest achieved a higher ROC–AUC score
* Building characteristics such as size, residential status, and fencing were influential

---

## 🏁 Conclusion

* Proper data cleaning and preprocessing significantly improved model performance
* Random Forest proved to be the better model for this problem
* The project demonstrates a complete machine learning pipeline suitable for real-world insurance risk analysis

---

## 🗂️ Project Structure

```
insurance-claim-prediction/
│
├── data/
│   └── Train_data.csv
│
├── notebooks/
│   └── insurance_claim_prediction.ipynb
│
├── README.md
```

---

## 🚀 Future Improvements

* Handle class imbalance using SMOTE or class weights
* Perform advanced hyperparameter tuning
* Experiment with Gradient Boosting models (XGBoost, LightGBM)
* Deploy the model as an API

---

## 👤 Author

**Deborah Adeleye**
Aspiring Data Scientist | Machine Learning Enthusiast

---

## ⭐ Acknowledgement

This project was developed as part of a machine learning training and portfolio development exercise.
