# Titanic Data Cleaning & Preprocessing.

## 📌 Problem Statement
The goal of this project is to clean and preprocess the Titanic dataset to make it suitable for data analysis and machine learning.

---

## 📊 Dataset Details
- Dataset: Titanic Dataset
- Total Rows: 891
- Source: Public dataset

---

## ⚙️ Approach

### 1. Data Understanding
- Checked dataset structure using `.info()` and `.shape()`

### 2. Handling Missing Values
- Age → Filled using median
- Embarked → Filled using mode
- Cabin → Dropped due to high missing values

### 3. Duplicate Removal
- Checked and no duplicates found.

### 4. Data Type Conversion
- Converted categorical columns:
  - Pclass → category
  - Sex → category
  - Embarked → category

### 5. Column Renaming
- Renamed columns for better readability

---

## 📈 Results
- Clean dataset with no missing values
- Improved data quality
- Ready for analysis and machine learning

---

## 🛠️ Tools Used
- Python
- Pandas
- Google Colab

---

## 📁 Output
- cleaned_titanic.csv

---

## 🚀 Author
**Thangaraj T**
