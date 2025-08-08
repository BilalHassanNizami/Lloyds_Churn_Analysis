# LLOYDS Banking Group – Customer Churn Prediction

**Prepared by: Bilal Hassan Nizami**

**Data Analyst/Data Scientist**

## Project Overview
This project is part of the **Lloyds Banking Group Data Analytics Virtual Experience**.  
As a Data Analyst / Data Scientist, I conducted an **end-to-end churn analysis** to help the bank understand customer behavior, identify churn patterns, and develop retention strategies.

The project involves:
- Data cleaning, merging, and preprocessing from multiple datasets.
- Exploratory Data Analysis (EDA) to uncover churn drivers.
- Building and evaluating a **Random Forest Classifier** for churn prediction.
- Visualizing key customer insights.
- Delivering an executive report for stakeholders.

---

## Dataset
The project combines 5 datasets:
1. **Customer_Demographics** – Age, Gender, Marital Status, Income Level  
2. **Transaction_History** – Purchase details by category and date  
3. **Customer_Service** – Customer support interactions & resolutions  
4. **Online_Activity** – Login frequency and service usage  
5. **Churn_Status** – Binary churn indicator (0 = retained, 1 = churned)  

---

## Tools & Technologies
- **Python** (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
- **Jupyter Notebook**
- **Random Forest Classifier**
- **Data Visualization & EDA**

---

## Key Insights
- Certain **age groups** show higher churn risk.
- **Gender-based churn rate** differences were observed.
- Customers spending less on average are more likely to churn.
- Service issues with unresolved statuses correlate strongly with churn.

---

## Visualizations
- **Age Distribution of Customers** (Bar Plot)
- **Churn Rate by Gender** (Bar Plot)
- **Average Amount Spent by Churn Status** 
- **Customer Service Interactions by Resolution Status and Churn** (Bar Plot)

Plots are saved in the `plots/` directory.

---

## Model Performance
- Model: **Random Forest Classifier**
- Achieved high accuracy and recall for identifying churned customers.
- Balanced class distribution to handle data imbalance.

---

## Files in Repository
├── Lloyds_Customer_Churn_Analysis.ipynb # Main Jupyter Notebook
├── rf_churn_model.pkl # Trained Random Forest model
├── data/ # Raw datasets / Merged dataset/ Cleaned dataset
├── plots/ # Saved visualizations
├── README.md # Project documentation

---
