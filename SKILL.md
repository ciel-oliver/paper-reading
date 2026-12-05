---
name: paper-reading
version: 1.0.0
description: >-
  Read academic papers from PDFs, arXiv or publisher links, abstracts, or titles.
  Use for requests such as “速读这篇论文”, “帮我简单介绍一下这篇论文”,
  “精读这篇论文”, “我想详细了解这篇论文”, “讲清这篇论文的方法”,
  “整理论文笔记”, “提取完整方法链条”, and “这篇论文可以怎么延伸”,
  or when a user uploads a research-paper PDF. Supports short overviews,
  full explanations, focused questions, searchable notes, and research extensions.
---
# Paper Reading

A modular workflow that converts academic papers into understandable, technically accurate, searchable research knowledge and optional research directions.

## Default behavior
- Start with **Quick Reading** when the user shares a paper or asks for a general introduction without requesting depth.
- Honor requests for depth, a focused explanation, or personalization directly, including on the first turn.
- Follow the user's current language; default to Chinese if unclear.
- Core reading works without user memory.
- Separate paper facts, inference, hypotheses, and personal recommendations.
- Never claim files were saved unless file creation actually succeeded.

## Five stages
1. Quick Reading — give a one-screen overview of the problem, method, strongest evidence, and reading recommendation.
2. Deep Reading — self-contained explanation; fully dissect at most 3–5 core methods.
3. Research Notes — Understanding, Technical, Retrieval.
4. Research Extension — start with the paper's own limitations and future work, then connect supported gaps to 1–2 testable directions.
5. Personalization — optional connection to user context from platform memory or user-provided files.

## Command routing

Infer the user's intent from the whole request and the paper already in context. Treat these phrases as examples. Follow the requested scope and depth together. A question about whether a paper is worth a deep read calls for a short assessment. A detailed question about a particular method, figure, or equation calls for a focused explanation.

| Request | Load |
|---|---|
| 粗读、速读、快速了解、帮我简单介绍一下、值不值得精读 | `references/quick-reading.md` |
| 精读、想详细了解这篇论文、从头到尾讲一下、讲清整篇的方法和实验 | `references/deep-reading.md` |
| 讲清这篇论文的方法、讲讲它怎么做的、解释一个具体模块 | `references/commands.md` |
| 整理笔记、全文索引 | `references/notes.md` |
| 论文延伸、未解决问题、研究空白、论文方向 | `references/extension.md` |
| 结合我的项目、个性化建议 | `references/personalization.md` |
| 解释公式、Figure、定位方法、对比论文 | `references/commands.md` |

Load `references/input-handling.md`, `paper-types.md`, and `evidence-rules.md` as shared rules. Load `reproducibility.md` and domain checklists only when relevant. During Quick Reading, surface checklist details only when they change the interpretation or recommendation.

## Shared rules
- State source-access level before analysis; follow `references/input-handling.md`.
- Use `[论文 p.X]`, `[推断]`, `[假设]`, `[个人建议]`.
- PDF page numbering starts at the first PDF page as page 1.
- Inspect figures/tables/equations; do not invent missing details or references.
- Mermaid labels should be short and syntax-safe. Caption reconstructed diagrams: “简化重绘，非原图；依据论文 Figure X（PDF p.Y）整理。”
- Keep paper notes under `notes/`; keep user information under `memory/`.
- Personalization is optional; never copy personal information into public notes.
- Novelty claims require related-work verification.
