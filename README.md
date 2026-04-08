# Housing Assignment

> This project involves building a regression model to predict house prices for Surprise Housing, a US-based company entering the Australian market. The goal is to identify undervalued properties for investment using data analytics.

## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)

## General Information
- **Background**: Surprise Housing uses data analytics to purchase houses below their actual values and sell them at a higher price. The company is entering the Australian market and needs a model to predict property values.
- **Business Problem**: Build a regression model with regularization (Ridge and Lasso) to predict house prices, identify significant variables, and determine optimal lambda values for Ridge and Lasso regression.
- **Dataset**: The dataset used is `train.csv`, which contains housing data from Ames, Iowa, with features like lot area, overall quality, year built, basement details, living area, and more. It includes both numerical and categorical variables.

## Conclusions
- Significant variables in predicting house price include LotArea, OverallQual, OverallCond, YearBuilt, BsmtFinSF1, TotalBsmtSF, GrLivArea, and TotRmsAbvGrd.
- These variables describe the price well, with R2 scores of approximately 0.88 for training data and 0.94 for test data across models.
- Optimal alpha for Ridge regression is 20, and for Lasso is 200.
- Lasso regression performs slightly better on test data compared to Ridge, with higher R2 scores.

## Technologies Used
- numpy - 1.21.0
- pandas - 1.3.0
- seaborn - 0.11.0
- matplotlib - 3.4.0
- scikit-learn - 1.0.0
- statsmodels - 0.13.0

## Acknowledgements
- This project is based on the Ames Housing dataset from Kaggle.
- Inspired by regression modeling techniques for real estate pricing.
- References: Scikit-learn documentation and statsmodels guides.

## Contact
Created by Praveen Sivasankaran