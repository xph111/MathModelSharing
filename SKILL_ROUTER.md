# 数模 Skill 任务目录

这里按**当前对话想得到的结果**查找，不要求用户提到 Skill 名，也不做关键词硬匹配。结合刚讨论的文件、题号、图和用户的更正，重新判断本轮任务。只读取最相关的一个入口，确实跨阶段时再按依赖补读。

| 当前要做什么 | 用户可能怎么说 | 先读 | 分流判断 |
| --- | --- | --- | --- |
| 拆题、选方案、设计验证、求解 | “这题怎么拆？”“第二问先做什么模型？” | [mathmodel-contest](.agents/skills/mathmodel-contest/SKILL.md) | 通用解题讲解不等于要执行仓库工作；只有项目任务才加载。 |
| 论证怎么用图说清楚 | “这几张图怎么合成一张？”“这图太乱了”“像 Nature 那样排” | [mathmodel-figure-workflow](.agents/skills/mathmodel-figure-workflow/SKILL.md) | 先确定哪条结论、图型、面板分工和不确定性。需要做多面板或终稿 QA，再读[可视化手册](shared_files/06_agent_workflows/general/VISUALIZATION.md#出版级多面板与终稿验收)。 |
| 实际画图、改色板、修导出 | “标签挤了，改好导出可编辑 PDF”“把两张图的色条统一” | [scientific-visualization](.agents/skills/scientific-visualization/SKILL.md) | 已有图表方案时直接实施；不明确画什么时，先走上一行。 |
| 选择检验或解释区间 | “这组差异显著吗？”“这个区间怎么算？” | [statistical-analysis](.agents/skills/statistical-analysis/SKILL.md) | 若在审查一份既有结论，先走复核，再按需补统计。 |
| 查文献、接着上次的计划、写稿或润色 | “找判断这个假设的文献”“继续昨天的进度”“这段英文太绕” | [mathmodel-research-companion](.agents/skills/mathmodel-research-companion/SKILL.md) | 优先本地方法；只有需要上游细节时才读[科研 Skill 导航](shared_files/06_agent_workflows/general/RESEARCH_SKILLS.md)。 |
| 查验结果、代码、复现、交稿前最后检查 | “这幅图的数据对吗？”“再跑一遍核对”“帮我挑论文里的硬伤” | [mathmodel-review-repro](.agents/skills/mathmodel-review-repro/SKILL.md) | 核对可信度先于制图或润色。若发现图形表达问题，确认口径后再走制图路线。 |
| 只找项目文件或历史案例 | “上次亚太 C 题的 Q3 图表提示词在哪？” | [共享文件清单](shared_files/MANIFEST.md) | 按索引定位具体文件，不加载技能集，也不全库搜索。 |
| 与当前项目无关、闲聊或纯概念解释 | “为什么积分要这么写？”（没有项目指向） | 不载入仓库 Skill | 直接回答；不把普通聊天变成数模流程。 |

## 跟着对话换档

- “结果看起来不对”接在预测图后面时，先核对源数据及区间，不把它当作美化需求；“现在把文字和配色统一”才切到绘图实现。
- “先看看图里的数据可信不可信，再把它改得适合论文”：**复核 → 图表设计 → 绘图实现（确需改文件时）**。不要先润色疑似有误的结果。
- “把这段结果改成英文，别动数字”：走论文润色，不默认重跑模型或改图。
- 若仍不确定，先用安全的解释、只读检查或现有图建议推进；只有选择会明显改变结果或改动范围时才问一个具体问题。无需让用户选 Skill 名。
