# 通用数模工具箱

适用于下次比赛、课程建模和赛后复盘。辨认并遵守当次官方规则，不从旧赛题继承 AI 使用、稿件语言或提交格式。本库代码/资料不会因打开工作区而安装或运行。

## 如何让智能体找到它

1. 在支持仓库 Skill 的客户端，以 **包含 `AGENTS.md` 和 `.agents/skills/` 的仓库根目录**打开这个仓库；仅下载某一子目录不能保证发现。
2. 新建会话，说：“先从仓库 Skill 找适合当前任务的工作流。先给逐问总纲和验证计划，不动原始数据。”做图可以只说：“用数模可视化工作流优化这组图，先确认每张图支持的结论。”
3. Codex 和 Antigravity 按目录发现描述并在任务匹配时加载；具体客户端可能受工作区或权限设置影响。若 Skill 不出现，直接让智能体读 [根目录导航](../../../AGENTS.md) 或下列对应 `SKILL.md`。只在网页聊天中给 GitHub URL 并不等于安装 Skill。

官方参考：[Codex Skills](https://developers.openai.com/codex/skills)、[Antigravity Agent skills](https://antigravity.google/docs/skills)。

| 阶段 | 推荐 |
| --- | --- |
| 建模启动、选题、总纲、求解 | [mathmodel-contest](../../../.agents/skills/mathmodel-contest/SKILL.md) |
| 科研可视化与文章配图 | [mathmodel-figure-workflow](../../../.agents/skills/mathmodel-figure-workflow/SKILL.md) + [通用可视化手册](VISUALIZATION.md) |
| 需要实际绘图、色板或导出工具 | [scientific-visualization](../../../.agents/skills/scientific-visualization/SKILL.md) |
| 统计检验、假设和区间 | [statistical-analysis](../../../.agents/skills/statistical-analysis/SKILL.md) |
| 独立评审与复现 | [mathmodel-review-repro](../../../.agents/skills/mathmodel-review-repro/SKILL.md) |
| 文献调研、文件计划、起草与润色 | [mathmodel-research-companion](../../../.agents/skills/mathmodel-research-companion/SKILL.md) + [科研 Skill 导航](RESEARCH_SKILLS.md) |
| 不支持原生 Skill 的平台 | [通用可复制提示词](PROMPTS.md) |

[第三方技能版本与许可](UPSTREAM.md) · [2026 亚太 C 题示例](../apmcm-2026-c/README.md)
