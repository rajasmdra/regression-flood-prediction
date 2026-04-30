# House Price Prediction

## Project Overview
This project aims to predict flood probability or intensity based on environmental data and topographical metrics. By analyzing factors such as rainfall, humidity, and land cover, this project evaluates multiple regression models to determine the most accurate algorithm for flood risk estimation.

## Technologies and Libraries Used
The project is built using Python and relies on the following core libraries:
- **pandas**: For data manipulation and analysis.
- **Matplotlib**: For creating static, interactive, and animated visualizations.
- **Seaborn**: For statistical data visualization.
- **scikit-learn**: For machine learning model implementation, preprocessing, and evaluation metrics.

## Machine Learning Models Evaluated
To find the best performing algorithm for this dataset, the following classification models were implemented and compared:
- **Linear Regression**
- **Least Angle Regression (LARS)**
- **Gradient Boosting Regressor (GBR)**

## Methodology
The project follows a standard machine learning pipeline:
- **Data Preprocessing:** Cleaning the dataset, handling missing values, encoding categorical variables, and feature scaling.
- **Exploratory Data Analysis (EDA):** Understanding data distributions and feature correlations using Matplotlib and Seaborn.
- **Model Training:** Splitting the data into training and testing sets, and training the five distinct classification models.
- **Evaluation and Comparison:** Assessing each model's performance using standard error metrics such as Mean Absolute Error (MAE), Mean Squared Error (MSE), R-Squared Error to determine the most effective predictor of house price.

## Dataset
**House Prices - Advanced Regression Techniques**
*Link:* https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/overview