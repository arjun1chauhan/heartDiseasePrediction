# Heart Disease Prediction 🩺

A binary classification project that utilizes Machine Learning to predict heart disease presence based on medical data.

## 📌 Project Overview

Heart disease is a leading cause of mortality globally. This project leverages clinical data (such as age, cholesterol levels, and heart rate) to build a predictive model that can assist healthcare providers in early diagnosis.

## 🛠 Tech Stack

* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## 📊 Dataset

The model is trained on the **UCI Heart Disease Dataset**, which contains 14 key health attributes, including:

* `age`, `sex`, `cp` (chest pain type)
* `trestbps` (resting blood pressure)
* `chol` (serum cholestoral)
* `thalach` (maximum heart rate achieved)

## 🚀 Key Features

* **Exploratory Data Analysis (EDA):** Visualized correlations and feature distributions to understand key risk factors.
* **Model Comparison:** Evaluated Logistic Regression, K-Nearest Neighbors, and Random Forest.
* **Hyperparameter Tuning:** Optimized the final model using `RandomizedSearchCV` for better precision and recall.

## 📈 Results

* **Best Model:** [Logistic regression]
* **Accuracy:** [80 %]
* **Key Finding:** Chest pain type (`cp`) and maximum heart rate (`thalach`) were the strongest predictors of heart disease
