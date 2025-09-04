# 🏨 GTC ML Project 1 - Data Cleaning & Preprocessing Challenge

## 📌 Objective
The goal of this project is to build a **robust data preprocessing pipeline** for a hotel booking cancellation prediction model.  
We are not building the final ML model yet — instead, we focus on cleaning, transforming, and preparing the dataset so that future models can be trained effectively.

---

## 📂 Dataset
- **File:** `hotel_bookings.csv`  
- **Source:** Property Management System (PMS)  
- Contains booking details such as guest demographics, booking channels, stay durations, and cancellation information.

---

## 🚀 Project Workflow

### **Phase 1: Exploratory Data Analysis (EDA) & Data Quality Report**
- Loaded the raw dataset and reviewed summary statistics (`.info()`, `.describe()`).
- Identified missing values across multiple columns (e.g., `company`, `agent`, `children`, `country`).
- Visualized missing data using **Missingno** plots and heatmaps.
- Detected outliers in numerical features (`adr`, `lead_time`) using **boxplots** and the IQR method.
- Documented main data quality issues:  
  - Missing values  
  - Duplicates  
  - Extreme outliers  
  - Incorrect data types in date columns  

---

### **Phase 2: Data Cleaning**
- **Handled Missing Values:**
  - `company` & `agent`: replaced NaN with **0**.  
  - `country`: imputed with **mode**.  
  - `children`: imputed with **median**.  
- **Duplicates:** identified and removed exact duplicate rows.  
- **Outliers:** capped `adr` values > 1000 to **1000**, and limited `lead_time` to **365 days**.  
- **Data Types:** converted date fields (e.g., `reservation_status_date`) to `datetime`.  

---

### **Phase 3: Feature Engineering & Preprocessing**
- **New Features Created:**
  - `total_guests = adults + children + babies`  
  - `total_nights = stays_in_weekend_nights + stays_in_week_nights`  
  - `is_family = 1 if (children + babies > 0) else 0`  
- **Encoding Categorical Variables:**
  - One-Hot Encoding for low-cardinality columns (`meal`, `market_segment`, `hotel`, `deposit_type`).  
  - Frequency Encoding for high-cardinality column (`country`).  
- **Data Leakage Removal:** dropped `reservation_status` and `reservation_status_date`.  
- **Final Split:** dataset divided into **train (80%)** and **test (20%)** sets.  

---

## 📊 Tools & Libraries
- Python  
- Pandas  
- Matplotlib, Seaborn, Missingno (EDA & visualization)  
- Scikit-learn (train-test split)  

---

## ✅ Final Output
- A **clean, machine-learning-ready dataset** free from duplicates, missing values, and leakage.  
- Train and test sets are prepared for future ML model development.  

---

## 📌 Next Steps
- Train baseline ML models (Logistic Regression, Random Forest, XGBoost).  
- Perform hyperparameter tuning.  
- Evaluate with metrics like Accuracy, Precision, Recall, and AUC.  
