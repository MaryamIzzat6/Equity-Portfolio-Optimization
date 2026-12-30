# Equity Portfolio Optimization

How much expected return would we be willing to give up for a more diversified portfolio?

As part of a five-member investment committee at the University of Connecticut, we evaluated nine stocks across technology, healthcare, and industrials. Using Modern Portfolio Theory, we explored how different investment allocations affected risk and expected return.

## Project Overview

We used historical stock prices from Yahoo Finance between January 2019 and December 2023 to construct and optimize an equity portfolio. We then evaluated its performance using 2024 market data.

Our analysis included:

- Stock screening and selection across three sectors
- Historical return, volatility, and correlation analysis
- Portfolio optimization and efficient frontier construction
- Diversification constraints and portfolio allocation
- Backtesting against the S&P 500

## My Contribution

As the portfolio designer, I focused on translating the optimization results into a practical investment recommendation.

The original model allocated the entire portfolio to just two companies, NVIDIA and Eli Lilly. To reduce concentration risk, I introduced two constraints:

- A maximum allocation of 40% per stock
- A maximum allocation of 50% per sector

I then compared the original and revised portfolios to evaluate the trade-off between diversification and expected return.

## Portfolio Comparison

| Holding | Original Portfolio | Recommended Portfolio |
|---------|-------------------:|----------------------:|
| NVIDIA (NVDA) | 51.95% | 40% |
| Eli Lilly (LLY) | 48.05% | 40% |
| Broadcom (AVGO) | 0% | 10% |
| GE | 0% | 10% |
| Expected Annual Return | 53.61% | 49.26% |
| Annualized Volatility | 33.74% | 30.97% |

## Key Findings

- Expanded the portfolio from two stocks to four across three sectors.
- Reduced estimated annual volatility by 2.77 percentage points.
- Accepted a 4.35 percentage point reduction in expected annual return in exchange for greater diversification.

While the revised portfolio reduced concentration risk, 80% remained invested in NVIDIA and Eli Lilly, leaving meaningful exposure to both companies.

## Backtesting Results

We evaluated a hypothetical $100,000 investment over 2024.

| Investment Strategy | Final Value | Total Return |
|---------------------|------------:|-------------:|
| Buy and Hold | $202,384.89 | 102.38% |
| Monthly Rebalancing | $197,308.45 | 97.31% |
| S&P 500 (SPY) | $125,589.31 | 25.59% |

Buy and hold outperformed monthly rebalancing during the backtesting period. However, the results cover only one year and may not reflect performance under different market conditions.

## Tools and Technologies

- **Programming:** Python
- **Data Analysis:** pandas, NumPy
- **Optimization:** SciPy
- **Visualization:** Matplotlib
- **Financial Data:** Yahoo Finance (yfinance)
- **Environment:** Google Colab, Jupyter Notebook

## Project Files

- [Python Notebook](Portfolio_Optimization.ipynb)
- [Investment Committee Presentation](Investment_Committee_Presentation.pdf)

## Academic Context

University of Connecticut  
BADM 3301 | Fall 2026  
Group 7 Investment Committee

This was a collaborative academic project completed by a five-member team. My primary responsibility was portfolio design, diversification constraints, and the final investment recommendation.
