# Volatility Prediction Using Statistical Models and Deep Learning

## Overview

This project focuses on forecasting Bitcoin (BTC-USD) market volatility using historical financial time-series data. It explores and compares statistical forecasting techniques and deep learning models to analyse market behaviour, identify volatility patterns and predict future volatility.

The project investigates traditional statistical approaches, including ARCH and GARCH-family models, alongside recurrent neural network architectures such as Long Short-Term Memory (LSTM) and Bidirectional LSTM.

The primary objective is to evaluate different forecasting approaches using quantitative performance metrics and identify an effective model for volatility prediction.
**Published Research Paper:**  
[https://www.ijert.org/research/volatility-prediction](https://www.ijert.org/research/volatility-prediction-IJERTV11IS050187.pdf)

**Summary of Bachelor-Thesis:**
https://drive.google.com/file/d/1PMzwRz2pWuPNfTWJltTaT9Laqw91tsg2/view?usp=drive_link


## Objectives

- Analyse historical Bitcoin market data to understand price movements and volatility patterns.
- Calculate realized volatility using historical price returns.
- Perform exploratory data analysis to identify temporal patterns and volatility clustering.
- Implement and compare statistical time-series forecasting models.
- Develop deep learning models using LSTM architectures.
- Evaluate forecasting performance using quantitative metrics.
- Identify a suitable model for predicting future volatility.

## Dataset

Historical Bitcoin market data was obtained using the Yahoo Finance API through the `yfinance` Python library.

**Dataset characteristics:**

- Asset: Bitcoin (BTC-USD)
- Data frequency: Daily
- Historical period: 2014–2022
- Features: Open, High, Low, Close and Volume
- Derived features: Percentage returns, logarithmic returns and realized volatility.

## Methodology

### 1. Data Collection and Preprocessing

Historical Bitcoin market data was collected and processed using Python.

The preprocessing stage included:

- Retrieving historical price information.
- Calculating daily percentage returns and logarithmic returns.
- Handling missing values.
- Calculating rolling realized volatility.
- Exploring volatility patterns across different time intervals.
- Scaling the data using MinMaxScaler.

Realized volatility was analysed using rolling windows of 7, 30, 60, 180 and 365 days.

### 2. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the behaviour and distribution of Bitcoin market volatility.

The analysis included:

- Historical closing-price trends.
- Daily returns and logarithmic returns.
- Realized volatility across different rolling windows.
- Monthly and yearly volatility distributions.
- Autocorrelation analysis of financial returns.
- Identification of volatility clustering and temporal patterns.

Visualisations were used to examine market behaviour and understand the characteristics of the time-series data.

### 3. Forecasting Models

Different forecasting approaches were implemented and evaluated.

#### Baseline Models

- Mean Baseline Model
- Random Walk Naive Forecasting

#### Statistical Models

- ARCH (Autoregressive Conditional Heteroskedasticity)
- GARCH (Generalized Autoregressive Conditional Heteroskedasticity)
- GJR-GARCH
- TARCH (Threshold Autoregressive Conditional Heteroskedasticity)

These models were explored to capture conditional heteroskedasticity, volatility persistence and asymmetric responses to market shocks.

#### Deep Learning Models

- Univariate LSTM
- Bidirectional LSTM
- Multivariate LSTM
- Multivariate Bidirectional LSTM

LSTM-based architectures were investigated to capture temporal dependencies and nonlinear relationships in financial time-series data.

### 4. Model Training and Evaluation

The forecasting models were evaluated using quantitative performance metrics.

The evaluation metrics included:

- **RMSE (Root Mean Squared Error):** Measures the magnitude of prediction errors.
- **RMSPE (Root Mean Squared Percentage Error):** Measures prediction errors relative to actual values.

The modelling process considered out-of-sample forecasting performance and the risk of overfitting.

Predicted volatility values were compared against target values to assess the forecasting performance of the different approaches.

### 5. Final Model

The research identified a two-layer multivariate Bidirectional LSTM architecture as the best-performing model among the evaluated approaches.

The reported model configuration included:

| Parameter | Configuration |
|---|---|
| Model architecture | Multivariate Bidirectional LSTM |
| Number of LSTM layers | 2 |
| Lookback window | 30 days |
| Batch size | 64 |
| Training monitoring | Validation RMSPE |

The model was evaluated based on its ability to capture temporal dependencies and produce forecasts that closely followed the target volatility values.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Acquisition | yfinance |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy, Statsmodels, ARCH |
| Machine Learning | Scikit-learn |
| Deep Learning | LSTM, Bidirectional LSTM |
| Evaluation Metrics | RMSE, RMSPE |
| Development Environment | Jupyter Notebook |


## Research Publication

The project is associated with a research publication in the *International Journal of Engineering Research & Technology (IJERT)*.

- **Paper Title:** Volatility Prediction
- **Journal:** International Journal of Engineering Research & Technology (IJERT)
- **Volume:** 11
- **Issue:** 05
- **Publication Date:** May 2022
- **Paper ID:** IJERTV11IS050187
- **Pages:** 252–255

