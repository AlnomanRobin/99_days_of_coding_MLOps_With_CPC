Day-021: Exploratory Data Analysis (EDA) — Titanic Dataset 🚢

📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic Dataset using Python. The main objective is to understand the dataset, inspect its structure, identify missing values, perform data cleaning, analyze passenger information, and visualize patterns related to survival.

🎯 Objectives

- Understand the dataset using Pandas.
- Explore the first and last records.
- Analyze dataset structure and data types.
- Identify and handle missing values.
- Perform statistical analysis using "describe()".
- Visualize numerical distributions using histograms.
- Analyze passenger survival based on age and passenger class.
- Explore unique values and categorical relationships.

🛠️ Technologies & Libraries

Library| Purpose
Python| Programming Language
NumPy| Numerical Computing
Pandas| Data Manipulation
Matplotlib| Data Visualization
Seaborn| Statistical Visualization
SciPy| Statistical Analysis

📂 Dataset Information

Dataset: Titanic Dataset

- Total Rows: 418
- Total Columns: 12
- Numerical Columns: 7
- Categorical Columns: 5

Dataset Features

Column| Description
PassengerId| Unique passenger identifier
Survived| Survival status (0 = No, 1 = Yes)
Pclass| Passenger class
Name| Passenger name
Sex| Passenger gender
Age| Passenger age
SibSp| Number of siblings/spouses aboard
Parch| Number of parents/children aboard
Ticket| Ticket number
Fare| Ticket fare
Cabin| Cabin number
Embarked| Port of embarkation

🔍 Exploratory Data Analysis

1. Data Loading and Inspection

- "df.head()" — Displayed the first five rows.
- "df.tail()" — Displayed the last five rows.
- "df.info()" — Examined columns, data types, and non-null values.
- "df.describe()" — Generated descriptive statistical summaries.

2. Missing Value Analysis

Initially, missing values were identified:

Column| Missing Values
Age| 86
Fare| 1
Cabin| 327

3. Data Cleaning

Age:

Replaced missing Age values with the mean age.

df['Age'].fillna(df['Age'].mean(), inplace=True)

Cabin:

Replaced missing Cabin values with ""Unknown"".

df['Cabin'].fillna('Unknown', inplace=True)

After cleaning, Age and Cabin contained no missing values. However, one missing value remained in Fare.

4. Data Visualization

Created histograms to understand the distributions of numerical features.

df.hist(figsize=(20,15))
plt.show()

Used Seaborn Countplot to visualize survival counts across passenger classes.

sns.countplot(x='Pclass', hue='Survived', data=df)
plt.title('Survived Count')
plt.show()

5. Survival and Age Analysis

Compared the average ages of surviving and non-surviving passengers.

survivor_age = df[df['Survived'] == 1]['Age']
non_survivor_age = df[df['Survived'] == 0]['Age']

print(survivor_age.mean())
print(non_survivor_age.mean())

Results:

- Average age of survivors: 30.2724 years
- Average age of non-survivors: 30.2727 years

Note: Missing ages were replaced using the overall mean, which influences this comparison.

📊 Key Findings

1. Dataset Structure: The dataset contains 418 passenger records and 12 features.
2. Missing Values: Age, Fare, and Cabin initially contained missing values.
3. Data Cleaning: Mean imputation was applied to Age, while missing Cabin values were replaced with ""Unknown"".
4. Age Distribution: The average passenger age after imputation was approximately 30.27 years.
5. Survival Analysis: The average ages of survivors and non-survivors were nearly identical after imputation.
6. Passenger Class: A countplot was used to explore the relationship between passenger class and survival.

📈 Statistical Summary

Metric| Value
Total Passengers| 418
Average Age| 30.27
Average Fare| 35.63
Survival Mean| 0.3636
Minimum Age| 0.17
Maximum Age| 76

📁 Project Structure

Day-021/
│
├── day_021.ipynb
├── Titanic_Dataset.csv
└── README.md

🚀 How to Run This Project

1. Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project directory:

cd Day-021

3. Install the required libraries:

pip install numpy pandas matplotlib seaborn scipy

4. Place "Titanic_Dataset.csv" in the appropriate location.

5. Open the Jupyter Notebook:

jupyter notebook day_021.ipynb

6. Run all cells to explore the analysis.

📚 Learning Outcomes

Through this project, I practiced:

- Data loading and inspection.
- DataFrame exploration.
- Missing value detection and handling.
- Descriptive statistical analysis.
- Data visualization.
- Feature-based comparison.
- Basic statistical exploration using Python.

👨‍💻 Author

Al Noman Robin

B.Sc. in Computer Science & Engineering (CSE)

Learning Journey: Data Science & Machine Learning

---

⭐ If you find this project helpful, feel free to explore the repository and follow my learning journey!

