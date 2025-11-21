# Quantitative Trading Backtesting Engine
## Application of Statistical Methods to Financial Time Series Analysis

**Course Project Submission**  
*Statistics and Probability*  
Mark Johnston

---

## Project Overview

This Java-based quantitative trading backtesting system applies statistical modeling techniques to historical financial data for strategy evaluation and optimization. The project demonstrates practical applications of probability distributions, regression analysis, and statistical inference in a computational finance context.

---

## Statistical Methods Implemented

### 1. **Cumulative Distribution Functions (CDFs)**
- **Application**: Signal generation through relative extrema detection
- **Implementation**: Multi-series cumulative distributions identify statistical outliers in price movements
- **Purpose**: Convert continuous price data into probabilistic signals for trade entry/exit

### 2. **Exponential Regression Analysis**
- **Model**: `y = ae^(bx)`
- **Method**: Log-linear transformation for parameter estimation
- **Use Cases**: 
  - Trend detection in volatility surfaces
  - Growth/decay pattern identification in returns
  - Time-series forecasting of market regimes

### 3. **Volatility Modeling**
- **Implied Volatility**: Forward-looking variance estimates from option pricing models
- **Realized Volatility**: Historical standard deviation of returns
- **Statistical Comparison**: Divergence analysis between implied and realized measures

### 4. **Linear Regression & Slope Analysis**
- **Rate of Change Calculations**: Multi-window regression slopes
- **Regime Detection**: Comparative analysis of short-term vs. long-term trends
- **Statistical Significance**: Evaluation of slope parameters across time horizons

### 5. **Moving Average Techniques**
- **Smoothing Functions**: Reduction of noise in time-series data
- **Statistical Properties**: Variance reduction through weighted averaging
- **Application**: Trend identification and mean reversion detection

### 6. **Bucket Analysis & Performance Distribution**
- **Stratification**: Partitioning results into performance buckets
- **Summary Statistics**: Mean, median, standard deviation by bucket
- **Win Rate Analysis**: Empirical probability distributions of trade outcomes

### 7. **Volatility Clustering**
- **GARCH-style Analysis**: Conditional heteroskedasticity modeling
- **Autocorrelation**: Detection of volatility persistence
- **Applications**: Risk management and position sizing

---

## System Architecture

### Core Components

**BackTest/**
- `eExponentialRegression.java`: Exponential curve fitting implementation
- `BasicBucketReadout.java`: Statistical aggregation and performance metrics
- `Trade.java` / `TradeLog.java`: P&L tracking and trade lifecycle management

**Model/**
- `Bar.java`: OHLCV data structure for price series
- `ImpliedVolaility.java`: Option-derived volatility model
- `RealizedVolatility.java`: Historical volatility calculations
- `RegressionCompareObject.java`: Multi-window regression comparisons

**Libraries/**
- `StockCalculationLibrary.java`: Statistical indicator computations
- Interfaces with volatility repositories for efficient caching

**Repository/**
- Database abstraction for volatility metrics
- Optimized storage and retrieval of statistical calculations

**Threads/**
- Multi-threaded data processing pipeline
- Parallel computation of statistical indicators
- Asynchronous backtesting framework

---

## Key Statistical Concepts Demonstrated

### Probability Theory
- Empirical cumulative distribution functions
- Probability density estimation
- Extreme value detection
- Risk probability calculations

### Regression Analysis
- Ordinary least squares (OLS) regression
- Log-linear transformation techniques
- Non-linear curve fitting
- Residual analysis

### Time Series Analysis
- Autocorrelation and partial autocorrelation
- Stationarity testing
- Trend decomposition
- Seasonality detection

### Statistical Inference
- Hypothesis testing for strategy validation
- Confidence intervals for expected returns
- Monte Carlo simulation (implicit in backtesting)
- Parameter optimization via maximum likelihood

---

## Technical Implementation

**Language**: Java  
**Build System**: Gradle  
**Key Libraries**: 
- Statistical computations: Custom implementations
- Data structures: Java Collections Framework
- Concurrency: java.util.concurrent

**Architecture Pattern**: Repository pattern with multi-threaded processing

---

## Sample Output

The system generates statistical summaries including:
- Trade win rates by bucket
- Average P&L distributions
- Volatility regime classifications
- Regression slope distributions
- CDF-based signal statistics

Example outputs are stored in `CDF_Backtest_Output.xlsx` demonstrating bucketed performance analysis.

---

## Educational Value

This project demonstrates:
1. **Practical Application**: Real-world use of statistical methods in quantitative finance
2. **Computational Implementation**: Translation of theoretical concepts into working code
3. **Data Analysis**: Processing and analyzing large-scale financial time series
4. **Performance Optimization**: Efficient statistical computations through caching and multithreading

The codebase integrates multiple statistical techniques into a cohesive system for quantitative strategy research, showcasing both theoretical understanding and practical programming skills.

---

## Future Extensions

- Bayesian inference for parameter estimation
- Machine learning integration (random forests, neural networks)
- More sophisticated GARCH models
- Multi-asset correlation analysis
- Portfolio-level risk metrics (Sharpe ratio, maximum drawdown)

---

## Documentation

Additional technical documentation is available in the `/documentation` directory, including:
- Detailed API specifications
- Statistical methodology references
- Performance benchmarking results

---

**Note**: This project was developed as part of coursework in Statistics and Probability, demonstrating the application of statistical methods to computational finance problems.
