# -Hackathon---Insurance_Amount_prediction
Analyse the SecureLife Insurance Brokers dataset for medical costs and details of individuals and build a predictive model.
# 🏥 Healthcare Cost Prediction using Linear Regression

## 📌 Project Overview
This project focuses on predicting **annual healthcare expenses (in USD)** for individual customers using a **Linear Regression model**. The solution is designed for **SecureLife Insurance Brokers** to help recommend appropriate insurance coverage amounts for new applicants based on their personal characteristics and lifestyle factors.

Accurate cost prediction enables insurance providers to assess risk, optimize pricing strategies, and offer personalized insurance plans.

---

## 🎯 Objective
To build a machine learning model that predicts **annual medical costs** for customers using demographic and health-related features.

### Primary Goal
- Predict yearly medical expenses (USD) for new insurance applicants
- Assist in recommending suitable insurance coverage amounts

---

## 📊 Dataset Description

The dataset is divided into **training** and **testing** datasets.

### 🗂️ Train Dataset (`train.csv`)
Contains labeled data used to train the model.

| Feature | Description |
|------|------------|
| age | Age of the patient |
| sex | Gender of the patient |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status (yes / no) |
| region | Residential region |
| charges | Annual medical cost (USD) *(Target Variable)* |

---

### 🗂️ Test Dataset (`test.csv`)
Contains **unlabeled data** used for generating predictions.

| Feature | Description |
|------|------------|
| age | Age of the patient |
| sex | Gender of the patient |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status (yes / no) |
| region | Residential region |

---

## ⚙️ Methodology

The following steps were performed to build the prediction model:

1. **Data Preprocessing**
   - Handled categorical variables using encoding techniques
   - Checked for missing values and data inconsistencies
   - Scaled numerical features where required

2. **Exploratory Data Analysis (EDA)**
   - Analyzed relationships between features and medical charges
   - Identified key cost-driving factors such as smoking status and BMI

3. **Model Development**
   - Built a **Linear Regression** model
   - Trained the model using the training dataset

4. **Model Evaluation**
   - Evaluated performance using **Root Mean Squared Error (RMSE)**
   - Optimized model to minimize prediction error

5. **Prediction**
   - Generated medical cost predictions for the test dataset
   - Prepared submission file in the required format

---

## 📈 Evaluation Metric

### Root Mean Squared Error (RMSE)
RMSE is used to measure the model’s prediction accuracy.

\[
RMSE = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}
\]

- Lower RMSE indicates better model performance

---

## 📤 Submission Format

The final output is a `.csv` file with **268 predictions** plus a header row.

### Required Columns:
| Column Name | Description |
|------------|------------|
| customer_id | Unique identifier for each customer |
| charges | Predicted annual healthcare cost (USD) |

A sample submission file was used as a reference to ensure correct formatting.

---

## 🛠️ Tech Stack
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  

---

## 📌 Key Insights
- Smoking status is a major driver of healthcare costs
- BMI and age significantly influence annual medical expenses
- Linear Regression provides a strong baseline model for cost prediction

---

## 🚀 Future Improvements
- Experiment with advanced regression models (Ridge, Lasso, Random Forest)
- Incorporate interaction features for better accuracy
- Deploy the model as a web-based insurance cost estimator

---

## 📫 Author
**Rahul Naidu**  
Cognitive AI Developer | Data Scientist  
LinkedIn: https://www.linkedin.com/in/naidu1999
