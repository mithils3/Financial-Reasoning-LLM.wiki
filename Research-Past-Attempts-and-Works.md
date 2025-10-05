Currently working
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

---------------------------------------------------IN Progress ------------------------------------------------------------




