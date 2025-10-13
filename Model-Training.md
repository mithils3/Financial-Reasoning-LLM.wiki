# Phase 3: Model Training

This page documents the training methodology, configuration, and process for our Financial LLM that learns to execute market actions based on news analysis.

## Training Strategy Overview

### Core Approach
We're implementing a **multi-stage training pipeline**:
1. **Domain Adaptation Pre-training** - Financial language understanding
2. **Instruction Tuning** - Teaching the model to follow trading instructions  
3. **Reinforcement Learning from Human Feedback (RLHF)** - Aligning with profitable trading behavior

## Architecture Specifications

### Base Model Selection
- **Primary Candidate:** `microsoft/DialoGPT-medium` or `microsoft/DialoGPT-large`
- **Alternative:** Fine-tuned `Llama-2-7b` or `Mistral-7B`
- **Rationale:** Need strong conversational capabilities combined with reasoning

### Model Modifications
```python
# Custom head for trading actions
class TradingHead(nn.Module):
    def __init__(self, hidden_size, num_actions=4):
        super().__init__()
        self.action_classifier = nn.Linear(hidden_size, num_actions)
        self.confidence_regressor = nn.Linear(hidden_size, 1)
        
    def forward(self, hidden_states):
        action_logits = self.action_classifier(hidden_states[:, -1, :])
        confidence = torch.sigmoid(self.confidence_regressor(hidden_states[:, -1, :]))
        return action_logits, confidence 
```


## Training Stages

### Stage 1: Financial Language Pre-training
**Objective:** Adapt general language model to financial domain

**Dataset:**
- Financial news articles
- SEC filings (10-K, 10-Q)
- Earnings call transcripts
- Analyst reports

**Training Objective:** Causal language modeling

**Hyperparameters:**
- Learning Rate: 5e-5
- Batch Size: 32
- Epochs: 3
- Sequence Length: 512

---

### Stage 2: Supervised Fine-Tuning (SFT)
**Objective:** Teach model to generate trading actions from news

**Dataset Format:**
System: You are a trading algorithm. Analyze news and output trading actions.

User:
News: {news_text}
Market Context: {market_data}

Assistant:
Action: {BUY|SELL|HOLD|REDUCE}
Confidence: {0.85}
Reasoning: {trading_rationale}

text

**Training Data:**
- 50,000 labeled news-action pairs
- Time-period: 2010-2023
- Market coverage: SP500 constituents

**Hyperparameters:**
- Learning Rate: 1e-5
- Batch Size: 16
- Epochs: 5
- Warmup Steps: 100

---

### Stage 3: Reinforcement Learning (PPO)
**Objective:** Optimize for profitable trading behavior

**Reward Function Components:**
- Profit/Loss based on action correctness
- Confidence calibration penalty
- Risk-adjusted returns (Sharpe ratio)
- Drawdown prevention

**Action Space:**
- BUY
- SELL  
- HOLD
- REDUCE_POSITION

**Training Setup:**
- PPO with clipping range: 0.2
- Value function coefficient: 0.5
- Entropy coefficient: 0.01
- Gamma: 0.99

---

## Training Configuration

### Hyperparameters
```yaml
# Core Training Parameters
base_learning_rate: 1e-5
batch_size: 16
gradient_accumulation_steps: 4
max_grad_norm: 1.0
weight_decay: 0.01
warmup_ratio: 0.1

# LoRA Configuration
lora_r: 16
lora_alpha: 32
lora_dropout: 0.1
lora_target_modules: ["q_proj", "v_proj"]

# Optimization
optimizer: "adamw_torch"
lr_scheduler: "cosine"
max_steps: 10000
```
## Training Infrastructure & Monitoring

### Hardware Requirements
- **GPUs:** 4-8x A100 40GB/80GB (or equivalent)
- **VRAM:** ~40GB per GPU for 7B model
- **RAM:** 128GB+ system memory
- **Storage:** 1TB+ high-speed SSD for datasets

We need High-speed GPUs (A100/H100) are essential for handling long sequences, large batch sizes, and mixed-precision training efficiently during fine-tuning and RLHF for our model.
### Key Monitoring Metrics
```python
# Essential training metrics to track
training_metrics = {
    "action_accuracy": "Classification accuracy",
    "perplexity": "Language modeling quality", 
    "sharpe_ratio": "Risk-adjusted returns",
    "max_drawdown": "Worst peak-to-trough",
    "confidence_calibration": "Brier score"
}
