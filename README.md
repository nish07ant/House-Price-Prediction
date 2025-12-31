# 🏠 House Price Prediction using Machine Learning

This project builds an end-to-end machine learning pipeline to predict house sale prices using real-world housing data.
The goal of this project is not just to train a model, but to demonstrate the complete data science workflow — from raw data to meaningful predictions.

## 📌 Dataset
The dataset comes from Kaggle’s House Prices: Advanced Regression Techniques competition.

Target variable:
SalePrice — the final sale price of each house.

## 🔧 What this project does
- Loads raw CSV data
- Handles missing values
- Encodes categorical variables
- Explores relationships between features and house prices
- Trains a regression model
- Evaluates performance using RMSE
- Generates predictions for unseen houses

## 📊 Model Evaluation
The model is evaluated using Root Mean Squared Error (RMSE).
Lower RMSE means better predictive performance.

## 📁 Project Structure
house-price-prediction/
├── data/
├── notebooks/
├── outputs/
├── README.md
└── requirements.txt

## 🚀 How to run
pip install -r requirements.txt
jupyter notebook notebooks/house_price_analysis.ipynb
