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