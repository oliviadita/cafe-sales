# ☕ Cafe Sales Data Cleaning Project

### Before Cleaning 🤮<img width="945" height="427" alt="before_cleaning" src="https://github.com/user-attachments/assets/47539ba9-2154-442b-8737-facb777a3cb3" />

### After Cleaning 😍<img width="1045" height="427" alt="after_cleaning" src="https://github.com/user-attachments/assets/73b64446-4aff-4f08-ae78-fa4df39f39a3" />


## 📖 Overview
This project focuses on cleaning and preparing a **dirty dataset** of cafe sales transactions.  
The dataset contains intentional errors, missing values, and inconsistencies, making it an ideal practice case for **data cleaning and preprocessing** in Python.

- 📂 Dataset source: [Cafe Sales – Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

---

## 🎯 Objectives
- Identify and handle missing values across multiple columns.
- Correct invalid entries such as `"ERROR"` and `"UNKNOWN"`.
- Ensure logical consistency between `Quantity`, `Price Per Unit`, and `Total Spent`.
- Standardize date formats and handle invalid transaction dates.
- Document the cleaning process transparently for reproducibility.

---

## 📂 Dataset Description
- **Rows:** 10,000 transactions  
- **Columns:** 8 features  

| Column            | Description                                      | Issues Found |
|-------------------|--------------------------------------------------|--------------|
| Transaction ID    | Unique identifier for each transaction           | None |
| Item              | Product purchased (10 categories)                | 333 missing, invalid values |
| Quantity          | Number of items purchased                        | 138 missing |
| Price Per Unit    | Price of each item                               | 179 missing |
| Total Spent       | Total amount spent                               | 173 missing, inconsistent |
| Payment Method    | Payment type (5 categories)                      | 2,579 missing |
| Location          | Transaction location (5 categories)              | 3,265 missing |
| Transaction Date  | Date of transaction                              | 159 missing, inconsistent formats |

---

## 🛠️ Cleaning Steps
1. **Initial Exploration**  
   - Used `df.info()`, `df.describe()`, and `df.isnull().sum()` to assess data quality.

2. **Handling Missing Values**  
   - Numeric columns (`Quantity`, `Price Per Unit`, `Total Spent`) → filled with **median** or derived using logical formulas.  
   - Categorical columns (`Item`, `Payment Method`, `Location`) → filled with `"Unknown"`.

3. **Invalid Values**  
   - Replaced `"ERROR"` and `"UNKNOWN"` with `NaN` using `errors="coerce"`.

4. **Date Standardization**  
   - Converted `Transaction Date` to `datetime` format.  
   - Filled missing dates with **median date** and ensured consistency.

5. **Consistency Check**  
   - Verified that `Total Spent = Quantity × Price Per Unit`.  
   - Recalculated values where inconsistencies were found.  
   - Flagged corrected rows for transparency.

---

## 📊 Final Validation
- No remaining invalid values in numeric columns.  
- All categorical columns standardized.  
- Transaction dates consistent and usable.  
- Logical consistency enforced across sales-related columns.

---

## 🚀 Next Steps
- Perform **Exploratory Data Analysis (EDA)** to identify sales trends.  
- Visualize item popularity, payment method distribution, and location-based sales.  
- Build dashboards or reports for business insights.

---

## 🧰 Tools Used
- **Python 3**  
- **Pandas** for data manipulation  
- **NumPy** for numerical operations  
- **Jupyter Notebook** for documentation and reproducibility  

---

## 📌 Key Learnings
- Importance of handling missing and invalid values systematically.  
- Using logical relationships between columns for smarter imputation.  
- Documenting every cleaning decision to ensure transparency and reproducibility.  

---

## ✨ Author
Created by **Olivia** as part of a professional data cleaning portfolio project.
