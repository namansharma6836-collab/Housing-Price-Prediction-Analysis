🏠 Housing Price Prediction & Analysis

📌 Project Overview

This project focuses on analysing housing data, identifying factors that influence house prices, and developing machine learning models to predict housing prices.

The project combines Exploratory Data Analysis (EDA), statistical analysis, machine learning and Power BI visualisation to understand housing market trends and patterns.

🎯 Project Objectives

Understand the housing dataset through exploratory data analysis.

Identify relationships between house prices and property features.

Perform data cleaning and preprocessing.

Apply feature engineering techniques.

Build and compare different regression models.

Improve model performance using hyperparameter tuning.

Develop an interactive Power BI dashboard for housing data analysis.

📂 Dataset Information

The dataset contains 545 records and 13 columns.

Numerical Features

Price

Area

Bedrooms

Bathrooms

Stories

Parking

Categorical Features

Main Road

Guestroom

Basement

Hot Water Heating

Air Conditioning

Preferred Area

Furnishing Status

Target Variable: Price

🛠️ Tools & Technologies

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Power BI

DAX

📊 Exploratory Data Analysis (EDA)

The following techniques were used:

Dataset inspection using head(), info() and describe().

Missing value and duplicate checking.

Distribution analysis using histograms.

Outlier detection using boxplots and IQR.

Correlation analysis using a heatmap.

Skewness analysis.

Scatter plots to examine relationships between features.

Statistical analysis of numerical variables.

⚙️ Data Preprocessing & Feature Engineering

Separated numerical and categorical features.

Applied One-Hot Encoding to categorical variables.

Performed feature scaling using StandardScaler.

Created additional features:

Area per Bedroom

Total Facilities

Divided the dataset into training and testing sets.

🤖 Machine Learning Models

The following regression algorithms were implemented and evaluated:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

K-Nearest Neighbors (KNN)

Support Vector Regression (SVR)

Gradient Boosting Regressor

Model Evaluation

Models were evaluated using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R² Score

Hyperparameter Tuning

GridSearchCV was used to optimise the Random Forest Regressor by testing different hyperparameter combinations.

📈 Power BI Dashboard

An interactive Power BI dashboard was developed with two report pages.

Page 1 – Housing Overview

Total Houses

Average House Price

Average Area

Average Bedrooms

Average House Price by Bedrooms

House Price vs Area

Houses by Furnishing Status

Page 2 – Housing Factors Analysis

Average House Price by Stories

Average House Price by Air Conditioning

Average House Price by Bathrooms

Average House Price by Parking

Average House Price by Main Road

Interactive slicers allow users to explore housing data based on different property features.

📁 Project Structure

Housing-Price-Prediction-Analysis/
│
├── Python-Analysis/
│   ├── Housing-Price-Prediction.ipynb
│   └── Housing.csv
│
├── PowerBI-Dashboard/
│   ├── Housing-Price-Analysis.pbix
│   └── Dashboard-Screenshots/
│
└── README.md

📸 Dashboard Preview

Housing Overview

Add your first Power BI dashboard screenshot here.

Housing Factors Analysis

Add your second Power BI dashboard screenshot here.

📌 Key Learnings

Practical experience with data cleaning and exploratory data analysis.

Understanding relationships between numerical and categorical variables.

Applying feature engineering and preprocessing techniques.

Implementing and evaluating regression algorithms.

Performing hyperparameter tuning.

Creating interactive dashboards using Power BI.

👨‍💻 Author

Naman Sharma

Diploma in Computer Engineering
