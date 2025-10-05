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

---------------------------------------------------IN Progress ------------------------------------------------------------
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
 






