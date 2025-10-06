Training language models to follow instructions with human feedback -> https://arxiv.org/abs/2203.02155

# BloombergGPT:
## Websites:
* Paper on it: https://arxiv.org/abs/2303.17564
* Bloomberg page: https://www.bloomberg.com/company/press/bloomberggpt-50-billion-parameter-llm-tuned-finance/
## Details:
* Description: An LLM developed by Bloomberg supports Natural Language Processing for financial services in the finance industry.
* Close-sourced GPT
* Model: Uses decoder-only causal language based on BLOOM
* Data source: Bloomberg internal financial data, with other general data
- Financial dataset: 
<img width="470" height="590" alt="Screenshot 2025-10-05 at 3 48 32 PM" src="https://github.com/user-attachments/assets/41963e94-299b-413c-bef1-e3edc0151d0c" />

- Common Dataset:
<img width="539" height="214" alt="Screenshot 2025-10-05 at 3 48 53 PM" src="https://github.com/user-attachments/assets/c5477893-c6a5-4eb2-bc6a-7743acefd123" />

* Results: 
- Results on financial domain tasks:
<img width="721" height="313" alt="Screenshot 2025-10-05 at 3 53 18 PM" src="https://github.com/user-attachments/assets/1c46454a-481f-4a05-9566-bd1e2fe55fa3" />

- Example in/outputs:
> Input: Get me the last price and market cap for Apple

> Output: get(px_last,cur_mkt_cap) for([’AAPL US Equity’])

> Input: Tesla price

> Output: get(px_last) for([’TSLA US Equity’])

> Input: Get the yield and spread for EC527035 Corp and AL580550 Corp

> Output: get(yield,spread) for([’EC527035 Corp’,’AL580550 Corp’])

> Input: Apple and IBM market cap and eps

> Output: get(cur_mkt_cap,is_eps) for([’AAPL US Equity’,’IBM US Equity’])

> Input: industry subgroup of IBM, Apple, Microsoft, Google

> Output: get(industry_subgroup()) for([’AAPL US Equity’,’IBM US Equity’,

> ’MSFT US Equity’,’ GOOGL US Equity

* Past Attempts: Though it outperformed many open-sourced models, advanced general-purpose models outperform BloombergGPT, such as ChatGPT 4.
- It excels at joint tasks like Named Entity Recognition and Disambiguation 

# FinGPT
## Websites:
* GitHub: https://github.com/AI4Finance-Foundation/FinGPT
* Official website: https://huggingface.co/FinGPT
* Paper: https://arxiv.org/abs/2306.06031

## Details:
* Description: Taking a data-centric approach, with potential application of roboadvising, algorithmic trading, and low-code development.
* Open-sourced LLM
* Model: LLaMA2
* Framework:
<img width="823" height="495" alt="Screenshot 2025-10-05 at 4 22 39 PM" src="https://github.com/user-attachments/assets/50ae06d5-648c-4769-9e03-fd1b6b01a08e" />

* Data source: FinGPT does not provide a percentage of datasets; rather, it lists the data sources:
> 1. Financial news
> 2. Social Media
> 3. Filings
> 4. Trends
> 5. Academic datasets


* Results: 
* example in/outputs:
> Input: Instruction: What is the sentiment of this news? Please choose an answer from {negative/neutral/positive}. Input: L&T has also        > committed to redeeming the remaining shares by the end of 2011.

> Output: neutral
Example 3: Income statement summary 
> Input: Instruction: Provide a summary and analysis of the company's income statement, including year-on-year trends for revenues, operating > income, and net income. Input: [Raw financial data from the income statement]

> Output: Revenues were $10M (up 5% from $9.5M last year), with a gross profit of $4M (40% gross margin), operating income $1M (10% operating margin), and net income $0.8M (8% net margin). This indicates a healthy revenue growth, though profit margins remain relatively stable.

> Advantage: Though it is weaker than Bloomberg, it uses fewer GPU hours for training

# InvestLM
## Websites:
* Official website: https://investlm.hkust.edu.hk/
* Github: https://github.com/AbaciNLP/InvestLM
* Paper: https://arxiv.org/abs/2309.13064
## Details: 
* Description: InvestLM is a Generative AI for Finance and Investment developed by HKUST(Hong Kong University of Science and Technology) 
* Open-sourced GPT
* Model: open-source LLaMA foundation mode
Similar to FInGPT, InvestLM gives a list of Data, 
* Instructional Dataset: 
> 1. Stackexchange QFin: a set of questions with answers from the quantitative finance board.
> 2. CFA questions: Chartered Financial Analyst Questions with answers
> 3. Academic Journals: Economic journals, such as Journal of Finance
> 4. Textbooks 
> 5. SEC filings
> 6. Financial NLP tasks: manually respond to augment the label instead of directly use the corresponding label as the output
> 7. Investment questions
Break down: 
<img width="451" height="328" alt="Screenshot 2025-10-05 at 5 07 17 PM" src="https://github.com/user-attachments/assets/100edea0-2967-4d26-81a1-ebafbf07291d" />

* Results: 
Evaluation:
<img width="864" height="278" alt="Screenshot 2025-10-05 at 5 08 08 PM" src="https://github.com/user-attachments/assets/07e46b9c-9ce4-4d86-bd2a-70bd014178a3" />

Benchmark comparison:         
<img width="873" height="348" alt="Screenshot 2025-10-05 at 5 08 59 PM" src="https://github.com/user-attachments/assets/6baafa65-e053-49f3-ad6f-747f0a0dcc04" />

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
```

# FinRL-DAPO-SR

**GitHub:** [https://github.com/Ruijian-Zha/FinRL-DAPO-SR](https://github.com/Ruijian-Zha/FinRL-DAPO-SR)  
**Paper:** [https://arxiv.org/abs/2505.06408](https://arxiv.org/abs/2505.06408)

---

## Overview
**FinRL-DAPO-SR** is an extension of **FinRL-DeepSeek**, implementing a novel **DAPO** algorithm that more tightly integrates **LLM-generated signals** with **price-based RL trading**. It aims to improve trading efficiency and performance over prior DeepSeek models.

---

## Features

| Feature | Description |
|---------|-------------|
| **Open-source** | Yes |
| **Model Architecture** | DeepSeek + DAPO algorithm for trading decisions |
| **Data Sources** | Price and news data (same as used in DeepSeek) |
| **Trading Agent** | RL-based DAPO algorithm tightly fused with LLM sentiment signals |

---

## Results
- **Performance:** Claimed improved efficiency and performance compared to previous DeepSeek versions  
- **Evaluation:** FinRL-DAPO-SR achieved 2nd place in Task 1 of the FinRL Contest 2025, demonstrating strong performance on the NASDAQ-100 by integrating DAPO with LLM-based sentiment and risk signals.
---

## Example Input/Output

**Input:**  

Apple issues optimistic outlook in Q2 earnings release

**Output:**  
```json
{
  "action": "BUY",
  "confidence": 0.79,
  "holding_period": "1d"
}
```