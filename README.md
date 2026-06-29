# 🚢 Titanic Survival Data Analysis and Visualization

## 📌 Project Overview

This project performs an end-to-end exploratory data analysis (EDA) on the famous **Titanic dataset**. The objective is to understand the factors that influenced passenger survival through data cleaning, preprocessing, visualization, feature engineering, encoding, and feature scaling.

The project demonstrates a complete data analysis workflow using Python and popular data science libraries.

---

## 🎯 Problem Statement

The goal of this project is to analyze the Titanic dataset to identify the factors that affected passenger survival.

The project includes:

- Data Loading
- Data Cleaning
- Missing Value Handling
- Data Manipulation
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Encoding
- Feature Scaling
- Data Visualization

---

## 📂 Dataset

The Titanic dataset contains information about passengers aboard the RMS Titanic, including:

- Passenger demographics
- Passenger class
- Ticket information
- Cabin details
- Fare paid
- Port of embarkation
- Survival status

### Target Variable

| Value | Meaning |
|--------|----------|
| 0 | Did Not Survive |
| 1 | Survived |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📚 Python Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.preprocessing import StandardScaler
```

---

# Project Workflow

## 1️⃣ Data Loading

The dataset was loaded into a Pandas DataFrame.

Initial inspection was performed using:

- `df.head()`
- `df.info()`
- `df.describe()`
- `df.shape`

These functions helped understand:

- Dataset dimensions
- Data types
- Missing values
- Statistical summary

---

## 2️⃣ Data Cleaning and Preprocessing

The dataset required several preprocessing steps before analysis.

### ✔ Handling Missing Values

- Missing values in **Age** were replaced using the **median**
- Missing values in **Embarked** were replaced using the **mode**
- The **Cabin** column was removed because it contained a large number of missing values

### ✔ Removing Duplicates

Duplicate records were checked and removed if present.

### ✔ Data Type Verification

The data types of all columns were verified to ensure numerical and categorical variables were correctly identified.

---

## 3️⃣ Data Manipulation

Several transformations were performed:

- Dropped unnecessary columns
  - PassengerId
  - Name
  - Ticket

- Selected useful columns

- Created feature subsets

- Filtered passengers based on

  - Survival
  - Gender
  - Passenger Class

---

## 4️⃣ Exploratory Data Analysis (EDA)

Several visualizations were created to understand patterns within the dataset.

### 📊 Survival Distribution

**Observation**

- More passengers died than survived.

---

### 👨👩 Gender Distribution

**Observation**

- Male passengers were significantly higher in number.

---

### ❤️ Survival by Gender

**Observation**

- Female passengers had a much higher survival rate than males.

---

### 🎂 Age Distribution

**Observation**

- Most passengers were between **20 and 40 years old**.

---

### 🚢 Passenger Class Distribution

**Observation**

- Most passengers belonged to **Third Class**.

---

### 🛟 Survival by Passenger Class

**Observation**

- First Class passengers had the highest survival rate.
- Third Class passengers had the lowest survival rate.

---

### 💰 Age vs Fare

A scatter plot was used to analyze the relationship between Age and Fare.

**Observation**

- No strong relationship exists between Age and Fare.
- Most passengers paid lower fares.
- A few passengers paid exceptionally high fares (outliers).

---

### 🔥 Correlation Heatmap

**Observation**

- Passenger Class negatively correlated with survival.
- Fare positively correlated with survival.
- Age showed only a weak relationship with survival.

---

### 🥧 Gender Distribution (Pie Chart)

**Observation**

- Male passengers formed the majority of passengers.
- Female passengers represented a smaller proportion of the dataset.

---

## 5️⃣ Feature Engineering

New features were created to improve the dataset for future machine learning tasks.

Examples include:

- Age Groups
- Family Size
- Fare Categories

---

## 6️⃣ Encoding

Categorical variables were converted into numerical values.

Examples:

- Label Encoding
- One-Hot Encoding

---

## 7️⃣ Feature Scaling

Numerical features were standardized using **StandardScaler**.

Scaled Features:

- Age
- Fare

---

# 📈 Key Findings

### Survival

- Female passengers had a significantly higher survival rate.
- Children showed better survival chances than many adults.
- First Class passengers had the highest probability of survival.
- Third Class passengers experienced the highest mortality.

### Passenger Class

- Passenger Class strongly influenced survival.
- Wealthier passengers generally paid higher fares and survived more frequently.

### Fare

- Higher ticket fares were associated with better survival rates.

### Age

- Age alone was not a strong predictor of survival.

### Missing Data

- Cabin contained excessive missing values and was removed.
- Missing Age values were successfully imputed using the median.

---

# 📁 Project Structure

```
Titanic-Data-Analysis/
│
├── Titanic_Dataset.csv
├── Titanic_Data_Analysis.ipynb
├── README.md
└── images/
```

---

# 🚀 Future Improvements

- Build Machine Learning models
- Compare classification algorithms
- Hyperparameter tuning
- Model evaluation using Accuracy, Precision, Recall, and F1-score
- Deploy the model using Flask or Streamlit

---

# 🎯 Conclusion

This project successfully demonstrates the complete data analysis workflow using the Titanic dataset.

The project covered:

- Data Loading
- Data Cleaning
- Missing Value Handling
- Data Manipulation
- Exploratory Data Analysis
- Feature Engineering
- Encoding
- Feature Scaling
- Statistical Analysis
- Data Visualization

The analysis revealed that **gender**, **passenger class**, and **fare** were the most influential factors affecting passenger survival.

Overall, this project provides practical experience in Python-based data analysis and demonstrates the importance of data preprocessing and visualization in extracting meaningful insights from real-world datasets.

---

# ⭐ Author

**Khushboo Sahani**

If you found this project helpful, consider giving it a ⭐ on GitHub!
