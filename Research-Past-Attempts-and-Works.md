Currently working
Training language models to follow instructions with human feedback -> https://arxiv.org/abs/2203.02155

### BloombergGPT
## Intro:
BloombergGPT is a 50-million-parameter language model for a wide range of tasks in the financial industry.
BloombergGPT used the method of combining the public datasets and the financial datasets from financial language documents from the last 40 years.

## "Parallel Tokenizer Training"(page 10)
"Bloomberg uses a Unigram model instead of greedy merge-based sub-word tokenizers"
Due to the inefficient unigram tokenizers, BloombergGPT took a split-and-merge method: split the data into 22 domains and 256 chunks, then trained a tokenizer for each chunk, then 256 individual tokenizers -->  22 resulting tokenizers --> final tokenizer

## Data
Data training - 569billion tokens were used to train Bloomberg.
Data set components(page 6): 
<img width="553" height="725" alt="Screenshot 2025-10-02 at 4 54 02 PM" src="https://github.com/user-attachments/assets/39cac61a-75dc-4c32-9af8-0e2ac9e6394e" />

* Financial Data set: 363B tokens

## Source: https://arxiv.org/abs/2303.17564

