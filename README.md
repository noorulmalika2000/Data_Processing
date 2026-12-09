
# Diabetes Dataset – Data Preprocessing

## Project Overview
This project focuses on performing data preprocessing on a diabetes patient dataset using Python. The main objective is to clean the dataset, handle missing values and outliers, and transform the data into a suitable format for further analysis and machine learning.

## Dataset Information
- **Dataset:** Diabetes Patient Dataset
- **Original Shape:** 1009 rows and 15 columns
- **Source:** [Diabetes Dataset](https://raw.githubusercontent.com/GeethaGunasekaran1/Dataset_rep/refs/heads/main/diabetes.csv)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Tasks Performed

### 1. Data Loading and Inspection
- Loaded the dataset using Pandas.
- Inspected the first and last rows.
- Checked dataset shape, column names, data types, and information.
- Identified numerical and categorical columns.

### 2. Data Cleaning
- Renamed `ID` to `Visit_ID`.
- Renamed `No_Pation` to `Patient_ID`.
- Removed the unnecessary `Unnamed: 0` column.
- Standardized categorical values in Gender and CLASS.
- Identified and handled missing values.
- Used median imputation for numerical features and mode imputation for categorical features.
- Removed duplicate records.

### 3. Outlier Handling
- Retained outliers in AGE, HbA1c, and BMI.
- Applied the 99.5th percentile threshold for Cr.
- Applied the 99.9th percentile threshold for Urea.
- Used the IQR method to handle extreme outliers in LDL, VLDL, HDL, TG, and Chol.

### 4. Feature Engineering and Transformation
- Applied One-Hot Encoding to the Gender column.
- Used StandardScaler to standardize numerical medical features.
- Excluded patient and visit identifiers from scaling.

## Final Dataset
- **Final Shape:** 809 rows and 14 columns.
- Missing values were handled.
- Duplicate records were removed.
- Numerical features were standardized.
- Categorical features were encoded.

## Project Files
- `Data_Preprocessing.ipynb` – Jupyter Notebook containing the complete preprocessing workflow.
- `Assignment_5_Data_Preprocessing_Summary.pdf` – One-page project summary.

## Conclusion
The diabetes dataset was successfully cleaned, processed, and transformed. The final dataset is prepared for further exploratory data analysis and machine learning applications.

