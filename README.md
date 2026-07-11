# Stock Market Growth Prediction

## Open in Google Colab

You can open and run this notebook directly in Google Colab.
https://colab.research.google.com/drive/1Gxfo6mh0y-1Bkb7xptdgMB6sjoqBauFF#scrollTo=yfR-vOBJ7bMt

## Project Overview

This project explores the application of machine learning techniques to predict stock market growth using historical stock prices, company financial indicators, and macroeconomic data.

The project follows an end-to-end machine learning workflow, including data collection, preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction.

## Project Objectives

The main objectives of this project are to:

- Collect, integrate, and preprocess financial and macroeconomic data from multiple sources.
- Perform data cleaning and preprocessing.
- Explore relationships between variables through EDA.
- Engineer meaningful features for prediction.
- Train and compare multiple machine learning models.
- Evaluate model performance using classification metrics.
- Predict companies with the highest probability of future stock growth.

## Dataset

The dataset was created by integrating data from multiple sources, including:

- Yahoo Finance historical stock prices
- Company financial indicators
- Macroeconomic variables
- Market performance metrics

The final dataset includes stock returns, valuation metrics, profitability indicators, volatility measures, and macroeconomic features used for predicting future stock growth.

## Data Preprocessing

Several preprocessing steps were performed before model training:

- Missing value handling
- Duplicate detection and removal
- Outlier analysis
- Feature engineering
- Feature scaling
- Train-test split

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) was conducted to understand the data distribution, identify relationships between variables, and detect potential patterns before model training.

The analysis included:

- Distribution analysis
- Correlation heatmap
- Scatter plots
- Histograms
- Feature relationship analysis

## Machine Learning Models

The following machine learning models were implemented and compared:

- Random Forest
- Gradient Boosting
- Support Vector Machine (StandardScaler)
- Support Vector Machine (MinMaxScaler)

Model performance was evaluated using:

- Accuracy
- ROC-AUC Score
- Confusion Matrix
- ROC Curve
- Feature Importance Analysis

## Results

The trained models were compared based on their predictive performance on the test dataset.

| Model | Test Accuracy |
|-------|--------------:|
| Random Forest | 70.6% |
| Gradient Boosting | 69.9% |
| SVM (StandardScaler) | 70.6% |
| SVM (MinMaxScaler) | 70.6% |

The project also includes feature importance analysis and prediction of companies with the highest probability of future stock growth.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- yfinance
- Jupyter Notebook
- Git
- GitHub
  
## Repository Structure

```text
Stock-Market-Growth-Prediction/
│
├── Stock_Market_Growth_Prediction.ipynb
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Open the notebook in Jupyter Notebook or Google Colab.
4. Run all cells sequentially to reproduce the analysis and results.
