# **Phase 3: Model Evaluation Roadmap**

### **Training and Testing Periods**
- **Training Period:** January 2021 → June 2024  
- **Testing (Evaluation) Period:** July 2024 → July 2025  
All evaluation will use **out-of-sample (OOS)** data from the testing period.

---

## **1. Setup**
- Freeze all model weights and parameters after June 2024.  
- Use realistic trading assumptions: **transaction costs**, **slippage**, and **execution delays**.  
- Simulate daily trading decisions using only information available before each trade time.

---

## **2. Benchmarks & Comparisons**
Evaluate the LLM strategy against:
1. **Market Benchmark:** S&P 500 (SPY) buy-and-hold performance.  
2. **Equal-Weighted Portfolio:** Simple average of universe returns.  
3. **News-Sentiment Baseline:** Trade directionally on positive vs. negative tone using sentiment scores.  
4. *(Optional)* **Non-LLM Model:** Linear regression or XGBoost trained on structured sentiment features for comparison.

---

## **3. Core Performance Metrics**

| **Category** | **Metric** | **Purpose** |
|---------------|-------------|--------------|
| **Return** | Total Return, CAGR | Evaluate profitability over testing period. |
| **Risk** | Annualized Volatility, Max Drawdown | Quantify downside and variability. |
| **Efficiency** | Turnover, Average Holding Period | Assess trading frequency and practicality. |
| **Risk-Adjusted Return** | **Sharpe Ratio**, Sortino Ratio | Measure return per unit of risk. |
| **Stability** | Rolling 3M Sharpe, Hit Rate (% of profitable trades) | Check consistency of edge over time. |
| **Tail Risk** | Value-at-Risk (VaR), Expected Shortfall | Evaluate exposure to extreme losses. |

> **Example Targets:**  
> Sharpe ≥ 1.0 (net of costs) • Max Drawdown ≤ 15% • Win Rate ≥ 52% • Stable performance across quarters

---

## **4. Statistical Significance Testing**

### **a. Bootstrap Testing**
- Perform **block bootstrap resampling** on daily PnL (to preserve autocorrelation).  
- Compute confidence intervals for average return, Sharpe ratio, and hit rate.  
- Evaluate how often simulated outcomes outperform the baseline.

### **b. t-Test / p-Value**
- Conduct a **one-sample t-test** to test if mean daily return > 0.  
- Record **p-value**:  
  - *p* < 0.05 → statistically significant alpha  
  - *p* ≥ 0.05 → possible noise  
- Use results to determine if observed profitability is statistically meaningful.

---

## **5. Qualitative Review**
- Analyze top winning and losing trades to understand **what types of news signals worked** or failed.  
- Identify **model blind spots**, e.g.:
  - Misinterpreted sarcasm or irony  
  - Poor handling of delayed reactions  
  - Overconfidence in certain tickers or event types  
- Confirm that successful trades are **economically and logically explainable** (not random).

---

**Final Deliverable:**  
A comprehensive **Evaluation Report** including:
- Key metrics vs. benchmarks  
- Bootstrap and t-test results  
- Trade examples and qualitative insights  
- Clear recommendation: **Deploy / Tune / Discard**