# Options Arbitrage Trading System

![License](https://img.shields.io/badge/license-MIT-blue.svg)

A comprehensive Python-based framework for detecting and executing options arbitrage opportunities using Black-Scholes pricing models and delta-neutral hedging strategies.

## Overview 

This system processes over 16,000 market records to identify mispriced options, implement delta-neutral hedging, and validate profitability through simulation. The framework achieved a **total profit of €729.91** by systematically detecting and executing arbitrage opportunities in the provided dataset.

***

## Features 

* **Black-Scholes Pricing Engine**: Accurate option valuation using `call_value()`, `put_value()`, `call_delta()`, and `put_delta()` functions.
* **Arbitrage Detection**: Automated identification of mispricing opportunities with configurable thresholds.
* **Delta-Neutral Hedging**: Advanced risk management through systematic position balancing.
* **Real-time Data Processing**: Handles multi-dimensional market data with bid/ask spreads and volumes.
* **Comprehensive Analytics**: Detailed profit/loss tracking and performance metrics.

***

## System Architecture 

The framework follows a sequential pipeline architecture:

1.  **Data Ingestion**: Loads market data from a CSV file containing over 16,000 records.
2.  **Pricing Engine**: Implements the Black-Scholes model to calculate theoretical option values and deltas.
3.  **Analysis Framework**: A Jupyter Notebook is used for iterating through the data, detecting arbitrage opportunities, and simulating trades.
4.  **Output Generation**: Reports the executed trades, validates the strategy, and calculates the final profit and loss (P&L).

***

## Installation 

To get started, clone the repository and install the required dependencies.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/options-arbitrage-system.git](https://github.com/your-username/options-arbitrage-system.git)
    cd options-arbitrage-system
    ```

2.  **Install dependencies:**
    It's recommended to create a virtual environment first.
    ```bash
    pip install pandas numpy matplotlib scipy
    ```
    *Alternatively, if a `requirements.txt` file is available:*
    ```bash
    pip install -r requirements.txt
    ```

***

## Usage 

The core logic is executed within the `Options-Arbitrage-Analysis.ipynb` Jupyter Notebook.

1.  Place your market data file (e.g., `Options Arbitrage.csv`) in the root directory.
2.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
3.  Open the `Options-Arbitrage-Analysis.ipynb` file and run the cells sequentially to perform the analysis and see the results.

***

## Core Pricing Functions 

The Black-Scholes pricing engine is the heart of this system, providing the following core functions for European options:

* `call_value(S, K, T, r, sigma)`: Calculates the theoretical price of a call option.
* `put_value(S, K, T, r, sigma)`: Calculates the theoretical price of a put option.
* `call_delta(S, K, T, r, sigma)`: Calculates the delta (rate of change of the option price) for a call option.
* `put_delta(S, K, T, r, sigma)`: Calculates the delta for a put option.

Where:
- `S`: Underlying asset price
- `K`: Option strike price
- `T`: Time to expiry (in years)
- `r`: Risk-free interest rate
- `sigma`: Volatility of the underlying asset

***

## Results 

The system successfully identified and executed arbitrage opportunities, generating:

* **Total Profit**: **€729.91**
* **Strategy**: Delta-neutral hedging with systematic position management.
* **Data Coverage**: Analysis was performed on a complete market dataset.

***

## Dependencies

* [pandas](https://pandas.pydata.org/): For data manipulation and analysis.
* [numpy](https://numpy.org/): For mathematical computations.
* [matplotlib](https://matplotlib.org/): For visualization and plotting.
* [scipy](https://scipy.org/): Used for statistical functions in the Black-Scholes implementation.
