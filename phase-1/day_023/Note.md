Day-023: Titanic Dataset – EDA Findings

Three Key Findings

1. Dataset Overview: The Titanic dataset contains 418 rows and 12 columns. It includes passenger information such as age, sex, passenger class, fare, family members, and survival status.

2. Missing Value Analysis: The "Age" column had 86 missing values, while "Cabin" had 327 missing values. The "Fare" column also contained 1 missing value. These missing values indicate that the dataset required preprocessing before further analysis.

3. Feature Distribution: The "Age" values range from 0.17 to 76 years, while "Fare" ranges from 0 to 512.3292. The "Fare" column has a wide range of values, suggesting possible skewness and high-value observations.

Data Quality Issue

- The dataset contained missing values in three columns: "Age", "Fare", and "Cabin".
- I filled missing "Age" values using the mean and replaced missing "Cabin" values with ""Unknown"".
- One missing value in "Fare" remained unresolved.
- The notebook also generated a Pandas FutureWarning because of the use of "inplace=True" during missing-value replacement.

Three-Line Reflection

- What I built: I performed Exploratory Data Analysis (EDA) on the Titanic dataset using Pandas, NumPy, Seaborn, and Matplotlib.
- What broke: Missing values in "Age", "Fare", and "Cabin" required data cleaning, and Pandas displayed a FutureWarning when using "inplace=True".
- What I learned: I learned how to inspect datasets, identify missing values, handle missing data, and understand the importance of data quality before further analysis.

---

Day-023 Completed | Learning Data Science & Machine Learning
