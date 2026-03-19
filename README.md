# Reliance Market Regime Discovery

## Overview
The **Reliance Market Regime Discovery** project analyzes the historical market data of Reliance Industries (`RELIANCE.NS`) to identify and classify distinct market regimes or environments (e.g., high volatility, low volatility, bullish, bearish trends). By transforming raw OHLCV (Open, High, Low, Close, Volume) data into stationary behavioral features, this project lays the groundwork for probabilistic clustering and advanced regime-based trading or risk management strategies.

## Data Source
Market data is sourced programmatically using the `yfinance` library. 
- **Ticker:** `RELIANCE.NS` (Reliance Industries, NSE)
- **Timeframe:** 2015-01-01 to 2025-01-01
- **Interval:** Daily (`1d`)

## Feature Engineering
Raw price levels are often non-stationary and do not provide an accurate representation of the underlying market mechanics. To solve this, the data is transformed into three key continuous features:

1. **Log Return** ($r_t$)
   Captures the direction and magnitude of daily price movements while normalizing returns and removing long-term trends.
   
2. **Rolling Volatility** ($\sigma_t$)
   Measures time-varying risk and uncertainty over a lookback window (e.g., 14 days), effectively distinguishing calm periods from stressed market conditions.

3. **Normalized Volume** ($Z_t$)
   Z-score standardized trading volume representing relative trading activity. It highlights unusually high or low market participation.

These engineered features convert raw market data into interpretable signals that describe **direction**, **risk**, and **participation**, enabling effective market regime discovery.

## Prerequisites
To run this notebook locally, ensure you have Python 3.8+ installed along with the following primary dependencies:

```bash
pip install pandas numpy yfinance matplotlib
```
*(Note: If the notebook utilizes clustering techniques like Gaussian Mixture Models or Hidden Markov Models later on, `scikit-learn` or `hmmlearn` may also be required.)*

## Usage
1. Clone the repository or download the project files.
2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook RelianceMarketRegimeDiscovery.ipynb
   ```
3. Run all the cells sequentially. The notebook will automatically download the required ticker data, process it, engineer the features, and generate visual plots of volatility and returns.

## Structure
- `RelianceMarketRegimeDiscovery.ipynb`: The main notebook containing data acquisition, exploratory data analysis (EDA), feature engineering, and visualizations.
- `reliance_raw_ohlcv.csv`: Generated output file containing the raw fetched stock parameters.

## Objectives and Impact
Recognizing market regimes is crucial in quantitative finance. Strategies that work exceptionally well in a trending, low-volatility bull market can be disastrous in a mean-reverting, highly volatile bear market. By mathematically identifying these regimes, one can dynamically adjust portfolio weights, alter trading strategy parameters, or tighten risk limits depending on the current underlying market environment.
