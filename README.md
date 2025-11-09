# gurobi-cvar-optimization

This project performs a comprehensive analysis of portfolio optimization using Conditional Value-at-Risk (CVaR) with daily stock data from 2019 (in-sample) and 2020 (out-of-sample), benchmarked against the NDX. Using Gurobi, it constructs and backtests several optimization strategies to manage tail risk.

The project is divided into key parts:
1.  **Baseline CVaR:** First, it solves for the optimal portfolio that minimizes the *average daily CVaR* for 2019 (at $\beta$=0.95) subject to a minimum return constraint. This "fixed" portfolio is then backtested on 2020 data, demonstrating its ability to reduce risk relative to the NDX.
2.  **Beta Sensitivity:** A sensitivity analysis is performed by re-running the optimization for different $\beta$ levels (0.90, 0.95, 0.99) to observe how portfolio composition and risk exposure change based on the investor's tail-risk aversion.
3.  **Minimax CVaR:** A more advanced "minimax" model is built to find the single portfolio that minimizes the *maximum monthly CVaR* from the 2019 data. This demonstrates the trade-off between lowering peak (worst-month) risk and raising the average risk.
4.  **Rolling Backtest:** Finally, a full 12-month rolling-window backtest is executed on the 2020 data. The portfolio is re-optimized at the start of each month using the prior 12 months of data. The results provide a realistic assessment of the strategy's performance, risk reduction, and associated portfolio turnover during the volatile 2020 market.
