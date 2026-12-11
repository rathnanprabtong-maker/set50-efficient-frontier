# Portfolio Optimization with the Markowitz Efficient Frontier

Mean-variance portfolio optimization on 8 Thai large-cap stocks, built in Python.
The project finds the minimum-variance and maximum-Sharpe portfolios, plots the
efficient frontier, and checks the results on data the optimizer never saw.

> For learning purposes only. This is not investment advice.

## Objective

Answer three questions using historical data:

1. How should capital be split across the stocks to get the best return per unit of risk?
2. What does the lowest-risk portfolio look like?
3. Do portfolios chosen from past data still work on later data (out-of-sample)?

## Data

| Item | Detail |
|---|---|
| Source | Yahoo Finance via `yfinance` (adjusted close prices) |
| Stocks | ADVANC, AOT, BDMS, CPALL, CPN, KBANK, PTT, SCC (`.BK`) |
| Period | 2020-01-01 to 2024-12-31 |
| Train set | 2020 - 2023 (used to estimate expected returns and covariance) |
| Test set | 2024 (used only for evaluation) |
| Risk-free rate | 2% per year (assumption) |

## Method

1. Compute daily returns and annualize them (mean x 252, covariance x 252).
2. Define portfolio return `w @ mu`, volatility `sqrt(w @ cov @ w)`, and Sharpe ratio `(return - rf) / volatility`.
3. Use `scipy.optimize.minimize` with constraints: weights sum to 1, each weight between 0 and 1 (long-only).
4. Generate 10,000 random portfolios for comparison.
5. Trace the efficient frontier by minimizing volatility at each target return.
6. Evaluate the optimized portfolios and an equal-weight benchmark on both the train and test sets (annualized return, volatility, Sharpe ratio, maximum drawdown).

## Results

![Efficient frontier](images/efficient_frontier.png)

The scatter shows 10,000 random portfolios colored by Sharpe ratio. The red line is the
efficient frontier, the red star is the minimum-variance portfolio, and the gold star is the
maximum-Sharpe portfolio.

### Portfolio weights (trained on 2020-2023)

| Stock | Min variance | Max Sharpe | Equal weight |
|---|---|---|---|
| ADVANC | 37.6% | 36.9% | 12.5% |
| AOT | 0.0% | 0.0% | 12.5% |
| BDMS | 12.7% | 25.5% | 12.5% |
| CPALL | 30.3% | 0.0% | 12.5% |
| CPN | 0.0% | 37.7% | 12.5% |
| KBANK | 0.0% | 0.0% | 12.5% |
| PTT | 0.8% | 0.0% | 12.5% |
| SCC | 18.6% | 0.0% | 12.5% |

Weights are rounded to four decimals, so columns may sum to 99.99%.

### Performance: train vs test

| Portfolio | Set | Return | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|---|
| Max Sharpe | Train | 8.1% | 21.5% | 0.28 | -31.6% |
| Max Sharpe | Test | 5.2% | 15.3% | 0.21 | -13.7% |
| Min variance | Train | 2.4% | 16.0% | 0.02 | -22.6% |
| Min variance | Test | 3.0% | 15.3% | 0.07 | -14.7% |
| Equal weight | Train | 3.7% | 19.7% | 0.08 | -32.1% |
| Equal weight | Test | -2.5% | 12.4% | -0.37 | -14.0% |

### Key observations

- **Out-of-sample, both optimized portfolios beat the equal-weight benchmark in 2024**
  (Max Sharpe +5.2%, Min variance +3.0%, Equal weight -2.5%). However, the test window is a
  single year, so the differences are not statistically conclusive.
- **The Max Sharpe ratio fell from 0.28 (train) to 0.21 (test)**, a modest decline. No severe
  overfitting is visible, but Sharpe ratios are low across all portfolios, meaning these stocks
  offered little excess return over the 2% risk-free rate.
- **The minimum-variance portfolio did not deliver the lowest out-of-sample volatility**
  (15.3% vs 12.4% for equal weight). Correlations estimated from 2020-2023 were not stable in
  2024, and the portfolio holds only four stocks, which limits diversification.
- **Max Sharpe is highly concentrated**: 100% of capital sits in three stocks (ADVANC 36.9%,
  CPN 37.7%, BDMS 25.5%). This is typical of mean-variance optimization, which favors stocks
  whose historical average return happened to be high.
- **The minimum-variance portfolio tilts toward defensive names** (ADVANC, CPALL, BDMS, SCC).
- **Volatility and drawdowns were lower for every portfolio in 2024** than in 2020-2023, which
  included the COVID period, so train and test are not measured under the same market conditions.

## How to run

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook eff.ipynb
```

Run all cells from top to bottom. An internet connection is needed to download prices.

## Limitations

- Only 8 stocks, all large caps that tend to move together, so the diversification benefit is limited.
- Expected returns estimated from historical averages are noisy, and the optimizer tends to
  favor stocks that were lucky in the past.
- The test period is a single year, so conclusions are weak. Walk-forward testing would be more reliable.
- Portfolios are evaluated as if rebalanced daily to fixed weights. Transaction costs, taxes,
  and realistic rebalancing frequency are not modeled.
- The risk-free rate is a fixed assumption, not the actual Thai government bond yield.

## Possible extensions

- Cap the weight per stock (for example 30%) to avoid concentration.
- Walk-forward backtest with rolling train/test windows.
- Compare against the SET or SET50 index as a benchmark.
- Use shrinkage estimators for the covariance matrix (for example Ledoit-Wolf).

## Tech stack

Python, pandas, NumPy, SciPy, Matplotlib, yfinance
