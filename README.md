# Clément Rambour

M2 student in Risk and Asset Management at Université Paris-Saclay, looking for a 6-month **Market Risk / PnL**
internship from March 2027.

My projects cover a trading desk's risk routine end to end: pricing and hedging an exotic, explaining the PnL every day,
measuring VaR and regulatory capital, and running the daily investigation with an AI copilot under guardrails.

| Project | What it does | Key result |
|---|---|---|
| [**lsv-neural-risk**](https://github.com/clement7cr/lsv-neural-risk) | Worst-of autocall under local-stochastic volatility (C++), neural surrogate trained on payoffs and their derivatives, proved VaR / ES error bounds, deep hedging | 1-day VaR 99% of 3.146% of notional against 3.148% with full revaluation, in milliseconds instead of 104 seconds; the deep-hedging gain is not confirmed on real data, and the README says so |
| [**pnl-explain-engine**](https://github.com/clement7cr/pnl-explain-engine) | Daily PnL explain by Greeks (equity options + EUR rates), front-office vs risk-system PnL, operational-break detection, FRTB P&L attribution test. Runs on simulated or real LSEG market data | On real LSEG data, the market-conditioned detector catches 97% of material breaks the day they happen (vs 77% for a threshold rule) with no false alarm on 28 stress days; reading the vol move at each option's own strike and expiry roughly halves the unexplained equity PnL |
| [**frtb-sa-engine**](https://github.com/clement7cr/frtb-sa-engine) | FRTB standardised approach (SBM, MAR21) in JAX: AAD sensitivities, Euler capital allocation, integrated-gradients explain of capital changes, capital-optimal hedging | Optimal hedge cuts capital by 69%, vs 13% for the textbook delta + DV01 hedge (61% vs 14% on real LSEG vols); validated against an independent implementation |
| [**risk-copilot**](https://github.com/clement7cr/risk-copilot) | AI copilot for the PnL analyst: investigates PnL breaks and capital moves with read-only tools on both engines, writes the morning report, a human approves | No invented numbers (every figure traced to a tool output), hash-chained audit log, evaluation on 326 labelled cases + 90 hold-out cases |
| [**risklens**](https://github.com/clement7cr/risklens) | Multi-asset portfolio risk engine: 5 VaR / ES methods, backtesting, stress tests, limits, API, dashboard, PDF; volatility forecasting with GJR-GARCH, HAR, LightGBM and LSTM | Out of sample 2013-2026 on 24 assets, forecast error 19% below RiskMetrics EWMA and average VaR 7.6% lower with as many exceptions |

**Stack:** Python, NumPy / pandas, JAX, C++ (pybind11), PyTorch, LightGBM, scikit-learn, LSEG Workspace (CodeBook), Claude API / MCP, pytest, GitHub Actions.
