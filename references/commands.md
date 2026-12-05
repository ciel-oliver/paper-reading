# Command Specifications

Use the requested scope first. A request for a full deep read takes precedence over an emphasis on methods. A specific topic stays focused, even if the user asks for detail. When scope remains ambiguous and the method is the topic, explain the method first and ask once whether to expand into a full deep read.

| User says | Response |
|---|---|
| 速读这篇论文 / 帮我简单介绍一下 / 这篇论文值得精读吗 | Use `references/quick-reading.md` for a one-screen overview or brief reading recommendation. |
| 我想详细了解这篇论文 / 精读这篇论文，请讲清方法和实验 | Use `references/deep-reading.md` for the whole paper. Give any requested section extra attention. |
| 请讲清楚这篇论文的方法 / 只讲其中一个模块 | Explain the purpose, inputs, steps, outputs, equations, and the method's role. Use the diagram fallback in `SKILL.md` when needed. |
| 先简单介绍一下，重点说说它怎么做的 | Keep the overview short and give the method more room within it. |
| 整理笔记 / 全文索引 | Use `references/notes.md` for three-layer notes under `notes/<paper-slug>/`. When writing is unavailable, return them in chat. |
| 提取完整方法链条 / 梳理训练与推理步骤 | Give a flowchart or a text arrow chain with indented branch notes. Explain each step's input, action, and output. Separate training from inference when applicable. |
| 论文延伸 / 研究空白 / 提出论文方向 | Use `references/extension.md`. Start with the author's limitations and future work, then propose 1–2 testable directions when requested. |
| 结合我的项目 / 个性化建议 | Use `references/personalization.md`. Recommend 1–3 options from available context or proceed with general suggestions. |
| 解释公式（2） | Verify the printed equation, then explain its variables, intuition, role, and source location. |
| 解释 Figure 2 / 这张图怎么看 | Explain visible nodes, arrows, data or control flow, and the relation to the paper. Flag any details that cannot be inspected. |
| 定位奖励函数 / 原文在哪里 | Return the terminology, section, verified PDF page if available, figure or equation, and useful search words. |
| 对比两篇论文 | Align problem, assumptions, method, data, evaluation, results, and limits. State the access level of each source. |
