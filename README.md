# 🩺 Health Risk Predictor AI

<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Poppins&size=28&pause=1000&color=00C2FF&center=true&vCenter=true&width=900&lines=AI-Powered+Health+Risk+Prediction;Machine+Learning+for+Healthcare;Predicting+Heart+Diabetes+Kidney+Diseases;Data+Analysis+%7C+EDA+%7C+Classification+Models" />

<br>

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

---

# 📌 Project Overview

**Health Risk Predictor AI** is a Machine Learning-based healthcare project designed to predict the risk of major diseases such as **Heart Disease, Diabetes, and Kidney Disease** using patient medical data.

The project combines:

- 📊 Exploratory Data Analysis (EDA)
- 🧹 Data Preprocessing
- 🤖 Classification Algorithms
- 📈 Predictive Analytics

to build intelligent models capable of identifying whether a patient is **at risk** or **not at risk** of a disease.

The main objective is to support **early diagnosis**, improve healthcare decision-making, and demonstrate the real-world application of Artificial Intelligence in the medical field.

---

# 📊 Dataset

The dataset contains healthcare records with multiple medical attributes and disease outcomes.

## 🔹 Features Included

- Age
- Blood Pressure
- Glucose Level
- BMI
- Insulin
- Cholesterol
- Heart Rate
- Creatinine
- Smoking Habit
- Family Medical History
- Disease Outcome (Target Variable)

The dataset includes both **numerical** and **categorical** values, making it suitable for real-world healthcare analysis and prediction tasks.

---

# ⚙️ Project Workflow

## 🧹 Data Preprocessing

- Handled missing values using imputation techniques
- Removed duplicate records
- Converted categorical data into numerical format
- Standardized and normalized features
- Performed feature selection for better performance

---

## 📈 Exploratory Data Analysis (EDA)

- Statistical Analysis
- Correlation Heatmaps
- Histograms & Distribution Plots
- Boxplots for Outlier Detection
- Scatter Plots & Comparison Graphs
- Disease-wise Visualizations

### 📌 Key Insight

Strong relationships were observed between health indicators such as:

- Glucose Level
- BMI
- Blood Pressure
- Cholesterol

and disease outcomes.

---

# 🤖 Machine Learning Models

## 🔹 Models Used

### Logistic Regression

- Used for binary classification
- Predicts probability of disease occurrence
- Simple and interpretable model

### Random Forest Classifier

- Ensemble learning algorithm
- Higher prediction accuracy
- Handles complex healthcare datasets effectively
- Reduces overfitting

---

# 📊 Model Training

| Parameter | Value |
|-----------|-------|
| Training Data | 80% |
| Testing Data | 20% |
| Problem Type | Classification |
| Output | At Risk / Not At Risk |

---

# 📈 Results & Observations

✅ Strong correlation found between medical parameters and disease outcomes  
✅ Random Forest achieved better performance than Logistic Regression  
✅ Feature engineering improved prediction accuracy  
✅ Machine Learning models effectively predicted disease risks  

### 📌 Observation

Random Forest performed better due to its ability to manage complex patterns and nonlinear relationships within healthcare datasets.

---

# 🧠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |

---

# 🎯 Key Learnings

- Importance of healthcare data preprocessing
- Understanding EDA techniques for medical datasets
- Building classification models using Machine Learning
- Comparing model performance using evaluation metrics
- Applying AI concepts to real-world healthcare problems

---

# 🚀 Future Improvements

- Add more disease prediction modules
- Implement Deep Learning models
- Use XGBoost for higher accuracy
- Deploy using Flask or Streamlit
- Build a real-time health prediction dashboard
- Add personalized health recommendations
- Integrate hospital management systems

---

# 📂 Project Structure

```bash
health-risk-predictor-ai/
│── dataset/
│── notebooks/
│── models/
│── visualizations/
│── app/
│── requirements.txt
│── README.md