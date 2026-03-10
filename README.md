# Pairs Trading Strategy

This project implements a simple **pairs trading strategy** based on statistical arbitrage.

Pairs trading exploits temporary deviations in the price relationship between two highly correlated assets. If the spread between the assets deviates from its historical equilibrium, the strategy enters positions expecting the spread to revert.

The project identifies a suitable pair of stocks and implements a mean-reversion trading strategy using spread z-scores.


# Methodology

The workflow consists of three main steps.

### Pair Selection

A set of large-cap US stocks is evaluated to identify suitable candidate pairs.

Each possible pair is tested using:

> Pearson correlation (to measure co-movement)

> Augmented Dickey-Fuller (ADF) test (to test for spread stationarity and hence exhibits reversion to the mean)

Pairs with **high correlation and stationary spreads** are considered suitable for statistical arbitrage.

Among the tested candidates, **Coca-Cola (KO) and PepsiCo (PEP)** emerge as the strongest pair.


### Hedge Ratio Estimation

The hedge ratio between the two assets is estimated using **Ordinary Least Squares (OLS)** regression:

```
PEP = α + β KO
```

The residual of this regression defines the **spread**, which represents deviations from the equilibrium relationship.


### Trading Strategy

A mean-reversion trading rule is applied based on the **spread z-score**.

Trading signals:

> Enter long spread when z-score < -1

> Enter short spread when z-score > 1

> Exit position when z-score returns to 0


# Data

Price data is downloaded using **Yahoo Finance** via the `yfinance` Python package.

Training period:
2018 – 2022

Testing period:
2023 – 2025


# Implementation

The analysis is implemented in a single Jupyter notebook:

```
Pairs trading.ipynb
```

The notebook performs:

- asset pair selection
- stationarity testing
- hedge ratio estimation
- spread construction
- signal generation
- backtesting of the trading strategy


# Requirements

The project uses standard Python libraries:

```
pandas
numpy
yfinance
statsmodels
matplotlib
```


# Purpose

This project illustrates the basic mechanics of **statistical arbitrage and pairs trading**, including:

- identifying cointegrated asset pairs
- constructing stationary spreads
- generating trading signals based on mean reversion
- evaluating strategy performance in a simple backtesting framework
