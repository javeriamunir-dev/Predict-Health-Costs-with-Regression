# 💰 Predict Health Costs with Regression

A **Machine Learning** project built with **Python** and **Scikit-Learn**, designed to **predict individual health insurance costs** based on demographic and lifestyle factors using **Linear Regression** and other regression techniques.  

Developed and trained entirely in **Google Colab**.

---

## 🧠 Overview

This project focuses on **predicting healthcare costs** using regression models.  
It leverages a dataset that contains information about individuals — such as **age**, **gender**, **BMI**, **children**, **smoking habits**, and **region** — to estimate their **medical insurance charges**.

By understanding these relationships, we can gain insights into how different factors affect medical expenses and improve cost predictions in real-world insurance systems.

---

## 🎯 Project Objective

The goal is to:
- Analyze patterns in healthcare cost data  
- Train a **Regression Model** to predict medical charges  
- Evaluate the model’s performance using standard metrics (MAE, RMSE, R²)  
- Visualize feature impacts on cost predictions  

---

## ⚙️ Technologies Used

| Tool / Library | Purpose |
|-----------------|----------|
| **Python 3** | Programming language |
| **Pandas, NumPy** | Data cleaning and manipulation |
| **Matplotlib, Seaborn** | Data visualization |
| **Scikit-learn** | Machine learning algorithms and evaluation |
| **Google Colab** | Development and execution environment |

---

## 🧩 Dataset Details

The dataset used in this project contains the following columns:

| Feature | Description |
|----------|-------------|
| `age` | Age of the insured person |
| `sex` | Gender (`male`, `female`) |
| `bmi` | Body Mass Index — a measure of body fat |
| `children` | Number of dependents covered by insurance |
| `smoker` | Whether the person is a smoker (`yes` / `no`) |
| `region` | Residential area (`northeast`, `northwest`, `southeast`, `southwest`) |
| `charges` | Individual medical insurance cost (target variable) |

**Total Records:** ~1,300  
**Type:** Supervised Regression  

---

## 🧮 Model Building Steps

### 1️⃣ Data Preprocessing
- Loaded the dataset and checked for missing values  
- Encoded categorical variables (e.g., `sex`, `smoker`, `region`)  
- Split data into **training** and **testing** sets  

### 2️⃣ Exploratory Data Analysis (EDA)
- Visualized data distributions and relationships  
- Found strong correlation between **smoking** and **charges**  
- Observed that higher **BMI** also increases cost  

### 3️⃣ Model Training
Used **Linear Regression** and compared with:
- **Lasso Regression**
- **Ridge Regression**
- **Random Forest Regressor (optional for comparison)**

```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

model = LinearRegression()

## 📈 Results & Insights

> ### ✅ Model Performance Highlights  
> - The regression model achieved **strong accuracy** in predicting healthcare costs.  
> - **Smoking** and **BMI** were found to be the most influential features.  
> - Visual analysis revealed **clear trends** between lifestyle choices and medical expenses.  

model.fit(X_train, y_train)
y_pred = model.predict(X_test)


