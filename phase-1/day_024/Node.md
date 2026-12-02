day_024 – Titanic Dataset EDA

Three Key Findings

1. Survival Distribution: The dataset contains 418 passengers. Approximately 36.36% survived, while 63.64% did not survive.

2. Fare Distribution: The "Fare" feature is right-skewed. Its mean is 35.63, while its median is 14.45. A few passengers paid significantly higher fares, with the maximum fare reaching 512.33.

3. Age Distribution: The average passenger age is approximately 30.27 years. The age ranges from 0.17 to 76 years. Missing age values were filled using the mean.

One Data Quality Issue

- The dataset contained missing values in three columns:
  - "Age": 86 missing values.
  - "Cabin": 327 missing values.
  - "Fare": 1 missing value.
- I filled missing "Age" values with the mean and missing "Cabin" values with ""Unknown"".
- One missing value in "Fare" remained unresolved.

Three Reflection Lines

- What I built: I performed Exploratory Data Analysis (EDA) on the Titanic dataset using Pandas, NumPy, Seaborn, Matplotlib, and SciPy. I explored data structure, missing values, descriptive statistics, histograms, and survival distributions.

- What broke: I encountered Pandas FutureWarnings while using "inplace=True" with "fillna()". The "Fare" column also had one unresolved missing value.

- What I learned: I learned how to identify missing values, handle incomplete data, understand numerical distributions, interpret skewness, and explore relationships between passenger features and survival.
