# Market Risk Management and Portfolio Analysis Using Python

## Project Overview

This project focuses on analysing financial market risk using Python and historical financial market data.

It evaluates the performance and risk characteristics of selected financial assets and an equally weighted investment portfolio.

The project applies financial risk management techniques, including historical returns analysis, annualised volatility, correlation analysis, Value at Risk (VaR) and stress testing.

It demonstrates how financial analysts and risk managers can use quantitative methods to understand market fluctuations and assess portfolio risk.

## Objectives

- Understand market risk and its importance in financial institutions.
- Analyse historical financial asset prices.
- Calculate daily and cumulative returns.
- Measure annualised volatility.
- Examine correlations between financial assets.
- Calculate historical Value at Risk (VaR).
- Perform portfolio stress testing.
- Interpret portfolio risk and potential financial losses.

## Data Sources

The notebook supports two data sources.

### Primary Data Source: Yahoo Finance

The default configuration uses Yahoo Finance through the yfinance Python library.

Selected assets:

- Nifty 50
- Reliance Industries
- HDFC Bank
- Gold ETF (GOLDBEES)

Historical period: January 2022 to December 2025.

Currency: INR.

### Alternative Data Source: Kaggle

The notebook also supports an alternative US financial market dataset.

Dataset: Price Volume Data for All US Stocks and ETFs.

Kaggle Link:
https://www.kaggle.com/datasets/borismarjanovic/price-volume-data-for-all-us-stocks-etfs

Selected assets:

- S&P 500 ETF
- Apple
- JPMorgan
- Gold ETF

Historical period: November 2013 to October 2017.

Currency: USD.

## Technologies and Libraries

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- yfinance
- KaggleHub

## Project Workflow

1. Import required Python libraries.
2. Select the financial market data source.
3. Download historical asset price data.
4. Clean and align financial price observations.
5. Calculate daily returns.
6. Analyse cumulative returns.
7. Calculate annualised volatility.
8. Perform correlation analysis.
9. Construct an equally weighted portfolio.
10. Calculate historical Value at Risk (VaR).
11. Conduct portfolio stress testing.
12. Generate financial risk reports.

## Risk Management Techniques

### 1. Historical Returns Analysis

Calculates daily percentage changes and cumulative asset returns to understand historical investment performance.

### 2. Volatility Analysis

Measures annualised volatility using daily return standard deviation and 252 trading days.

### 3. Correlation Analysis

Evaluates the relationship between asset returns to understand portfolio diversification.

### 4. Value at Risk (VaR)

Calculates one-day historical VaR at:

- 95% Confidence Level
- 99% Confidence Level

The analysis also estimates the corresponding monetary risk for an assumed portfolio value of 100,000 currency units.

### 5. Stress Testing

The project evaluates two hypothetical market scenarios:

- Equity Crash: Three equity exposures decline by 15%, while gold remains unchanged.
- Banking Shock + Gold Rise: Banking stock declines by 10%, gold increases by 8%, and other assets remain unchanged.

The impact on portfolio return, profit or loss and remaining portfolio value is calculated.

## Portfolio Construction

The project constructs an equally weighted portfolio with four assets.

Each asset receives a 25% allocation.

Initial portfolio value: 100,000 currency units.

## Output Files

The notebook generates:

- `market_adjusted_prices.csv`
- `market_daily_returns.csv`
- `market_var.csv`
- `market_stress.csv`

These files contain historical price data, calculated returns, VaR results and stress testing outcomes.

## Key Learning Outcomes

- Understanding financial market risk.
- Analysing historical investment returns.
- Measuring portfolio volatility.
- Understanding asset correlation.
- Applying historical VaR methodology.
- Evaluating portfolio diversification.
- Conducting financial stress testing.
- Interpreting market risk management results.

## How to Run the Project

1. Open the notebook using Google Colab or Jupyter Notebook.
2. Install the required Python libraries.
3. Select the required data source.
4. Run the notebook cells sequentially.
5. Review the return analysis, volatility, correlation, VaR and stress testing results.

## Important Disclaimer

This project is developed for educational and academic purposes.

Historical market performance does not guarantee future returns. Historical VaR is not a maximum possible loss, and actual market losses may exceed the calculated VaR. Stress-testing scenarios are hypothetical and do not represent predictions.

## Author

Developed as an academic Financial Technology practical project.
