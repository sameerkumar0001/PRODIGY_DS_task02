# PRODIGY_DS_task02
Project Overview
This repository contains the completion of Task 2 for the Data Science Internship at Prodigy InfoTech. The objective was to perform Data Cleaning and Exploratory Data Analysis (EDA) on the Titanic dataset to explore relationships between variables and identify patterns and trends in survival rates.

🛠️ Tools & Libraries Used
Python (Programming Language)
Jupyter Notebook (IDE)
Pandas & NumPy (Data Manipulation & Cleaning)
Matplotlib & Seaborn (Data Visualization)
#🧹 Data Cleaning The raw dataset contained missing values which were handled as follows:

Cabin: Dropped the column due to a high percentage of missing data.
Age: Filled missing values using the median age.
Embarked: Filled missing values using the mode (most frequent port).
#📊 Exploratory Data Analysis (EDA) Findings Through various visualizations, the following key trends were identified:

Overall Survival: The number of passengers who did not survive was significantly higher than those who did.
Survival by Gender: Females had a remarkably higher survival rate compared to males. ("Women and children first" protocol).
Survival by Passenger Class: 1st-class passengers had the highest survival rate, while 3rd-class passengers had the lowest, indicating a socio-economic factor in survival priorities.
📁 Files in this Repository
task2.ipynb: The Jupyter Notebook containing all the Python code for cleaning and EDA.
train.csv: The dataset used for analysis.
*.png: Saved visualizations from the EDA process.
