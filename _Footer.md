# FinRL-DeepSeek

**GitHub:** [https://github.com/benstaf/FinRL_DeepSeek](https://github.com/benstaf/FinRL_DeepSeek)  
**Paper:** [https://arxiv.org/abs/2502.07393](https://arxiv.org/abs/2502.07393)

---

## Overview
**FinRL-DeepSeek** is an **RL + LLM hybrid framework** that injects **LLM-based sentiment and risk signals** from financial news into a **risk-sensitive PPO (CPPO) trading agent**. It extends prior FinRL approaches by combining textual reasoning with traditional price-based trading features to improve risk-adjusted returns.

---

## Features

| Feature | Description |
|---------|-------------|
| **Open-source** | Yes |
| **Model Architecture** | LLaMA/DeepSeek-style LLM produces sentiment & risk signals; CPPO algorithm executes trades |
| **Data Sources** | FNSPID news dataset (Nasdaq news), historical price data |
| **Trading Agent** | Conditional Value-at-Risk Proximal Policy Optimization (CPPO) |

---

## Results
- **Backtests:** Improved risk-adjusted returns compared to baseline RL agents  
- **Metrics:** Evaluated using Information Ratio, CVaR, and Rachev Ratio  

---

## Example Input/Output

**Input:**  

Latest earnings report: Company A beats expectations, raises guidance

**Output:**  
```json
{
  "signal": "BUY",
  "confidence": 0.88,
  "risk_adjusted": 0.75
}
