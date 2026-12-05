# AlphaAgentEvo — Illustrative Method Chain
Seed Alpha → Policy LLM analysis → Candidate factor generation → External evaluation/backtesting tool → Multi-turn feedback and reflection → Hierarchical trajectory rewards → GRPO-style policy optimization during training → Policy weight update → Improved learned factor-evolution strategy.

Distinctions:
- The evaluation tool executes and scores candidates.
- The trajectory contains multi-turn reasoning and tool feedback.
- Reward evaluates multiple dimensions, not only factor IR.
- Model-weight updates occur during RL training, not automatically after every runtime factor search.
