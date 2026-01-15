📊 Titanic & Students Performance Dataset Analysis

This project contains exploratory data analysis (EDA) for two datasets:

Titanic Dataset

Students Performance Dataset

The goal is to understand:

Dataset structure

Data types

Missing values

Distribution of categorical & numerical variables

Target variable analysis

Dataset readiness for machine learning

🚀 How to Run the Project
1️⃣ Install Requirements

Make sure Python 3 is installed.

Install required libraries:

pip install pandas seaborn matplotlib

2️⃣ Run Jupyter Notebook

Launch Jupyter using:

jupyter notebook


Then open:

titanic.ipynb

students_performance.ipynb

Click Run All to execute all cells.

📊 Titanic Dataset Analysis Includes

✔ Loading dataset
✔ Inspecting first & last rows
✔ Printing column names
✔ info() and describe() analysis
✔ Missing values detection
✔ Checking unique values in categorical columns
✔ Target variable distribution (Survived)
✔ Plotting distribution using seaborn

📊 Students Performance Dataset Analysis Includes

✔ Auto-detecting delimiters (;, \t, ,)
✔ Safe loading of dataset
✔ Column inspection
✔ info() and describe() summaries
✔ Categorical unique value checks
✔ Missing value analysis
✔ Dataset shape (rows & columns)

📝 Observations Summary
Titanic Dataset

Contains both numerical and categorical features

Target variable: Survived

Missing values mainly in Age and Cabin

Suitable for ML classification tasks

Students Performance Dataset

Column names vary depending on dataset source

Some files use different separators (; or \t)

May require column cleanup

Suitable for regression or classification (depending on target variable)

🏁 Final Outcome

This analysis helps an intern understand:

How to load and inspect datasets

How to identify data types

How to detect missing values

How to analyze column distributions

How to determine dataset suitability for ML

📁 Project Folder Structure

Your project should look like:

project-folder/
│
├── titanic.ipynb
├── students_performance.ipynb
├── titanic.csv
├── students.csv
├── README.md
└── screenshots/ (optional)

