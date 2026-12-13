# Bahrain's Current Account: Economic Analysis & Oil Exports Forecasting

## Project Overview

This project explores Bahrain's Current Account through historical
economic analysis and predictive modeling, using quarterly data from
2018 Q1 to 2026 Q2.

The project investigates the main components of the Current Account,
identifies historical trends and economic drivers, and develops
statistical and machine learning models to forecast Bahrain's oil
exports for the third and fourth quarters of 2026.

## Project Objectives

- Clean and transform Bahrain's Balance of Payments data.
- Analyze historical trends in Bahrain's Current Account.
- Examine the contribution of each Current Account component.
- Identify seasonal patterns and significant economic fluctuations.
- Investigate the relationship between oil exports and economic indicators.
- Develop and compare multiple forecasting models.
- Forecast oil exports for 2026 Q3 and Q4.

## Data Sources

The project combines economic data from multiple sources:

| Source | Data |
|--------|------|
| Central Bank of Bahrain (CBB) | Balance of Payments |
| Federal Reserve Economic Data (FRED) | Brent Oil Price |
| Joint Organisations Data Initiative (JODI) | Refinery Throughput |
| U.S. Energy Information Administration (EIA) | Crude Oil Production |
| Bahrain Open Data Portal | Sectoral GDP |

## Dataset

- Frequency: Quarterly
- Period: 2018 Q1 – 2026 Q2
- Number of quarters: 34
- Target variable: Oil Exports (BD Million)
- Forecast horizon: 2026 Q3 and Q4

## Methodology

### 1. Data Cleaning and Preparation

- Extract quarterly Current Account observations.
- Remove annual observations and redundant aggregate rows.
- Restructure the Balance of Payments data into a long format.
- Standardize dates and variable names.
- Aggregate monthly economic indicators into quarterly observations.
- Merge economic indicators with historical oil exports.
- Identify missing values and potential multicollinearity.

### 2. Current Account Analysis

The analysis examines the four main components of Bahrain's
Current Account:

- Goods
- Services
- Primary Income
- Secondary Income

Exploratory data analysis includes:

- Historical Current Account trends.
- Component-level contributions.
- Year-over-year changes.
- Identification of major economic events.
- Analysis of seasonal patterns and fluctuations.

### 3. Oil Exports Analysis

Historical oil exports are examined to identify trends,
seasonal patterns, volatility and the impact of economic shocks.

Particular attention is given to the decline during the COVID-19
pandemic, the recovery in 2022 and the significant decline in 2026.

### 4. Economic Indicators

The following economic indicators are investigated as potential
predictors of Bahrain's oil exports:

| Indicator | Unit |
|-----------|------|
| Brent Oil Price | USD per Barrel |
| Refinery Throughput | Thousand Barrels per Day |
| Crude Oil Production | Thousand Barrels per Day |
| Manufacturing GDP | BD Million |
| Mining GDP | BD Million |

Correlation analysis and scatter plots are used to examine
the relationships between oil exports and economic indicators.

The final Multiple Linear Regression model uses three predictors:

- Brent Oil Price
- Refinery Throughput
- Crude Oil Production

### 5. Predictive Modeling

Multiple forecasting approaches are developed and compared,
including historical-only and economic indicator-based models.

#### Historical-Only Models

- Naive Forecasting
- Autoregressive Model (AR)
- Autoregressive Integrated Moving Average (ARIMA)
- Simple Exponential Smoothing (SES)
- Holt-Winters Exponential Smoothing

#### Economic Indicator-Based Models

- Simple Linear Regression
- Multiple Linear Regression
- ARIMAX

### 6. Model Evaluation

A chronological train-test split is used to preserve the
temporal structure of the dataset.

| Dataset | Period | Observations |
|---------|--------|--------------|
| Training | 2018 Q1 – 2024 Q4 | 28 |
| Testing | 2025 Q1 – 2026 Q2 | 6 |
| Forecasting | 2026 Q3 – 2026 Q4 | 2 |

Models are primarily evaluated using Mean Absolute Error (MAE).

## Model Performance

| Model | MAE (BD Million) |
|-------|-----------------:|
| Multiple Linear Regression | 224.83 |
| Autoregressive Model (AR1) | 241.20 |
| Holt-Winters | 242.05 |
| Naive Forecasting | 242.22 |
| Simple Exponential Smoothing | 242.22 |
| ARIMA | 242.22 |
| ARIMAX | 247.01 |
| Simple Linear Regression | 334.52 |

Multiple Linear Regression achieved the lowest reported MAE,
while AR1 achieved the lowest MAE among historical-only models.

However, indicator-based models were evaluated using observed
economic indicators from the testing period. Their results
represent conditional predictions rather than strictly
historical-only forecasts.

## Forecasting Results

Two forecasting approaches are used to estimate oil exports
for the remaining quarters of 2026.

### Multiple Linear Regression

The model incorporates economic indicators to produce
scenario-based forecasts.

| Economic Indicator | 2026 Q3 | 2026 Q4 |
|--------------------|--------:|--------:|
| Brent Oil Price | 91.30 | 108.41 |
| Refinery Throughput | 101.88 | 300.00 |
| Crude Oil Production | 87.50 | 130.00 |

The Q3 inputs incorporate available economic observations
and partial-quarter estimates.

The Q4 inputs represent an illustrative recovery scenario,
rather than confirmed economic projections.

### Autoregressive Model (AR1)

The AR1 model forecasts future oil exports using historical
oil export values without requiring external economic indicators.

### Forecast Comparison

| Model | 2026 Q3 | 2026 Q4 |
|-------|--------:|--------:|
| Multiple Linear Regression | ~538 | ~1,480 |
| AR1 | 347.83 | 473.64 |

All forecast values are expressed in BD Million.

The difference between the forecasts highlights the importance
of economic assumptions when predicting oil exports during
periods of uncertainty.

## Key Findings

- Goods are a major source of fluctuations in Bahrain's
  Current Account.
- Oil exports experienced significant declines during periods
  of economic disruption.
- Brent oil prices, refinery throughput and crude oil production
  exhibit positive relationships with oil exports.
- Oil prices alone are insufficient to explain changes in
  oil exports.
- Economic indicator-based models can incorporate different
  recovery scenarios.
- Historical-only models provide forecasts without requiring
  future economic indicator values.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Limitations

- Limited dataset of 34 quarterly observations.
- Missing recent GDP observations.
- Dependence on future economic indicator assumptions.
- Potential structural changes caused by unexpected economic
  and geopolitical events.
- Correlation does not imply causation.
- Differences in information availability across forecasting models.
- Limited ability to capture unprecedented economic shocks.

## Future Improvements

- Incorporate additional economic indicators.
- Extend the historical dataset.
- Develop separate forecasting models for economic indicators.
- Implement rolling-window time series validation.
- Develop alternative economic recovery scenarios.
- Incorporate forecast uncertainty and prediction intervals.
- Extend the forecasting framework to other components of
  Bahrain's Current Account.

## Conclusion

This project demonstrates how economic analysis, statistical
modeling and machine learning can be combined to investigate
Bahrain's external economic performance.

By comparing historical-only and economic indicator-based
forecasting approaches, the project highlights both the
potential and limitations of predictive modeling in uncertain
economic environments.

## Author

**Sara Dhaif**
