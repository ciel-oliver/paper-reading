# Command Specifications

Match natural phrasing by meaning. Use the scope and depth requested in the full sentence. The examples below show common cases.

| User says | Response |
|---|---|
| 速读这篇论文 / 帮我简单介绍一下这篇论文 | Use `quick-reading.md` for a short overview. |
| 这篇论文值得精读吗？ | Use `quick-reading.md` for a short assessment. |
| 我想要详细了解这篇论文，你给我讲一下 | Use `deep-reading.md` for a full explanation. |
| 精读这篇论文，请你讲清方法 | Use `deep-reading.md` and give the method particular attention. |
| 请你给我讲清楚这篇论文的方法 | Explain the method's purpose, inputs, steps, outputs, equations, and role in the paper. Add a diagram when helpful. |
| 详细讲一下这篇论文的公式（2） | Explain the equation, variables, intuition, and source location. |
| 先简单介绍一下，重点说说它是怎么做的 | Use `quick-reading.md` and emphasize the method within the short overview. |

整理笔记/全文索引: three-layer notes under notes/<paper-slug>/ or Markdown in chat if file writing unavailable.
提取完整方法链条: arrow chain plus detailed node explanations; separate training/runtime; flowchart required.
论文延伸/分析未解决问题/提出论文方向 follows `extension.md`. Start with the authors' limitations and future work, or give one sentence if neither is stated. Then link supported gaps to testable directions when requested.
结合我的项目: use optional available memory; 1–3 tailored recommendations and minimum viable experiments.
解释公式: exact formula, variables, intuition, example, role, source location; ask for source if unavailable.
解释 Figure X: explain nodes/arrows/data/control flow and relation to text; do not invent unreadable labels.
定位某个方法: terminology, section, PDF page, figure/table/equation, keywords.
对比论文: align problem, assumptions, architecture, method, data, experiments, results, limitations; disclose inaccessible sources.
