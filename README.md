# PRODIGY_DS_02
Internship task 2
# Titanic Dataset – Data Cleaning and Exploratory Data Analysis (EDA)

## Project Overview

This project performs **data cleaning and exploratory data analysis (EDA)** on the Titanic dataset obtained from Kaggle. The goal is to analyze the dataset, clean missing or inconsistent data, and explore relationships between different variables to identify patterns and trends that influenced passenger survival during the Titanic disaster.

## Dataset

The dataset used in this project is the **Titanic Dataset** from Kaggle. It contains information about passengers such as age, gender, ticket class, fare, and survival status.

Main features in the dataset include:

* PassengerId
* Survived
* Pclass (Passenger Class)
* Name
* Sex
* Age
* SibSp (Number of siblings/spouses aboard)
* Parch (Number of parents/children aboard)
* Fare
* Embarked (Port of Embarkation)

## Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

## Data Cleaning

The dataset contained missing and inconsistent values. The following steps were performed to clean the data:

1. Missing values in the **Age** column were replaced with the mean age.
2. Missing values in the **Embarked** column were filled with the most frequent value (mode).
3. The **Cabin** column was removed because it contained too many missing values.
4. Data types and structure of the dataset were verified.

## Exploratory Data Analysis (EDA)

EDA was conducted to explore patterns and relationships between variables.

The following analyses were performed:

* Distribution of passenger ages using histograms.
* Survival count analysis.
* Survival comparison between male and female passengers.
* Survival analysis based on passenger class.
* Correlation analysis between numerical variables using a heatmap.

## Key Findings

The analysis revealed several important patterns:

* Female passengers had a higher survival rate compared to male passengers.
* Passengers traveling in **first class** had better survival chances than those in third class.
* Younger passengers showed slightly higher survival rates.
* Passenger class and gender were strongly related to survival outcomes.

## Conclusion

This project demonstrates how **data cleaning and exploratory data analysis** help uncover patterns in real-world datasets. By cleaning missing values and visualizing relationships between variables, meaningful insights about the Titanic disaster were discovered.

## Future Improvements

Future work could include building machine learning models to predict passenger survival using the cleaned dataset.
