# Clément Rambour

M2 student in Risk and Asset Management at Université Paris-Saclay, looking for a 6-month **Market Risk / PnL**
internship from March 2027.

My projects rebuild a trading desk's risk routine end to end. They share **one book**: its PnL is explained
every day, its regulatory capital is computed, and an AI copilot runs the daily investigation under guardrails.

| Project | What it does | Key result |
|---|---|---|
| [**pnl-explain-engine**](https://github.com/clement7cr/pnl-explain-engine) | Daily PnL explain by Greeks (equity options + EUR rates), front-office vs risk-system PnL, operational-break detection, FRTB P&L attribution test. Runs on simulated or real LSEG market data | On real LSEG data, the market-conditioned detector catches 92.9% of material breaks the day they happen (vs 72.7% for a threshold rule) with no false alarm on 28 stress days |
| [**frtb-sa-engine**](https://github.com/clement7cr/frtb-sa-engine) | FRTB standardised approach (SBM, MAR21) in JAX: AAD sensitivities, Euler capital allocation, integrated-gradients explain of capital changes, capital-optimal hedging | Optimal hedge cuts capital by 69%, vs 13% for the textbook delta + DV01 hedge; validated against an independent implementation |
| [**risk-copilot**](https://github.com/clement7cr/risk-copilot) | AI copilot for the PnL analyst: investigates PnL breaks and capital moves with read-only tools on both engines, writes the morning report, a human approves | No invented numbers (every figure traced to a tool output), hash-chained audit log, evaluation on 326 labelled cases + 90 hold-out cases |

**Stack:** Python, NumPy / pandas, JAX, scikit-learn, LSEG Workspace (CodeBook), Claude API / MCP, pytest, GitHub Actions.
