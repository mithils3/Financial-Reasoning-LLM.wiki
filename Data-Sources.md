Research


https://github.com/Zdong104/FNSPID_Financial_News_Dataset/tree/main - dataset with news and links


Huggingface dataset link of news dataset that we can use as a base to scrape news articles for - https://huggingface.co/datasets/Mithilss/finance-data/viewer/default/train

Kaggle version: https://www.kaggle.com/datasets/miguelaenlle/massive-stock-news-analysis-db-for-nlpbacktests



Yahoo Finance API -> https://ranaroussi.github.io/yfinance/

Alpha Vantage API -> https://www.alphavantage.co/documentation/


Phase 1: Task List

Here you go — a **GitHub-ready checklist** version you can paste directly into your issue description 👇

---

### 🧩 **Phase 1 — Data Scraping, Cleaning & Creation**

**Goal:** Convert the collected financial-news dataset + stock-price data into a structured, high-quality corpus for model training.

* [ ] **Task 1 – Ingest and Parse Raw Data**

  * Load the dataset containing all news links after 2022 and metadata.
  * Parse and extract full article text.
  * Save intermediate JSONL (`id`, `date`, `title`, `text`, `ticker`).

* [ ] **Task 2 – Collect and Align Price Data**

  * Pull daily or minute-level OHLC + volume for each ticker (Yahoo Finance API, Polygon, etc.).
  * Align news articles to nearest trading timestamp (T+0 or T+1).
  * Save merged dataset with article and market context.

* [ ] **Task 3 – Clean and Normalize Text**

  * Remove boilerplate, HTML, duplicates, and malformed UTF-8.
  * Standardize company/ticker mentions and dates.
  * Drop short or non-financial articles.

* [ ] **Task 4 – Generate Labels and Metadata**

  * Compute post-event returns (e.g., 1-day Δ % close) or volatility tags as training labels and actions.
  * Optionally add sentiment (FinBERT / TextBlob).
  * Add topic, source, and region fields.

* [ ] **Task 5 – Format for LLM Training**

  * Convert to instruction-style JSONL format:

    ```json
    {"input": "News: <text>\nStock: <ticker>", "output": "<price_change or reasoning>"}
    ```
  * Split into train / val / test sets.

* [ ] **Task 6 – Documentation & Version Push**

  * Upload cleaned data to `data/final/`.
  * Summarize article count, tickers covered, and quality metrics.
