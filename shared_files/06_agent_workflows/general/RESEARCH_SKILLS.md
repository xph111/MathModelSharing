# 科研 Skill 导航

本页将给定名称映射到公开 GitHub 项目。以下是已核实能对应这些名称和用途的项目，不代表已确认公众号原文指向其中哪一个。同名候选不作为自动依赖。日常使用先走仓库自带的 [mathmodel-research-companion](../../../.agents/skills/mathmodel-research-companion/SKILL.md)；只有需要扩展功能时才阅读外部 Skill，不执行未经检查的安装命令、钩子或外部 API 调用。

## 可视化优先

- **Nature Skills**：优先看 [nature-figure](https://github.com/Yuan1z0825/nature-skills/blob/main/skills/nature-figure/SKILL.md)，尤其是[多面板证据组织](https://github.com/Yuan1z0825/nature-skills/blob/main/skills/nature-figure/references/multipanel-evidence-architecture.md)、[矢量流程图](https://github.com/Yuan1z0825/nature-skills/blob/main/skills/nature-figure/references/vector-schematic-workflow.md)和[终稿 QA](https://github.com/Yuan1z0825/nature-skills/blob/main/skills/nature-figure/references/qa-contract.md)。上游部分任务需要 [nature-shared](https://github.com/Yuan1z0825/nature-skills/blob/main/skills/nature-shared/SKILL.md)，不能只复制一个入口文件当作完整安装。[Apache-2.0](https://github.com/Yuan1z0825/nature-skills/blob/main/LICENSE)。本仓库的[可视化进阶](VISUALIZATION.md#出版级多面板与终稿验收)不依赖上游安装；具体期刊或赛事要求以当前官方材料为准。

## 按任务选一个，不叠加

| 名称 | GitHub 来源 | 用途及取舍 |
| --- | --- | --- |
| Academic Research Skills | [Imbad0202 原项目](https://github.com/Imbad0202/academic-research-skills)，另有 [Codex 版](https://github.com/Imbad0202/academic-research-skills-codex) | 文献调研、写作、评审与修订。非商业许可，只索引。[原项目许可](https://github.com/Imbad0202/academic-research-skills/blob/main/LICENSE) · [Codex 版许可](https://github.com/Imbad0202/academic-research-skills-codex/blob/main/LICENSE) |
| planning-with-files | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 长任务断点恢复与交接；本仓库直接提供三文件方法，不载入上游钩子。[MIT](https://github.com/OthmanAdi/planning-with-files/blob/master/LICENSE) |
| paper-writer | [HKUSTDial/Supervisor-Skills 下的 paper-writer](https://github.com/HKUSTDial/Supervisor-Skills/blob/main/skills/paper-writer/SKILL.md) | 有数据和文献后起草，按证据把关。非商业、相同方式共享，只索引。[CC BY-NC-SA 4.0](https://github.com/HKUSTDial/Supervisor-Skills/blob/main/LICENSE) |
| paper-polish | [同一套件下的 paper-polish](https://github.com/HKUSTDial/Supervisor-Skills/blob/main/skills/paper-polish/SKILL.md) | 不改变原意的英文编辑与中译英。与上行同属一个套件的明确配对候选。[CC BY-NC-SA 4.0](https://github.com/HKUSTDial/Supervisor-Skills/blob/main/LICENSE) |
| anti-defensive-writing | [Adkid-Zephyr 版](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill)、[Kiterlin 同名版](https://github.com/Kiterlin/anti-defensive-writing) | 句子直接说明证据与边界；不把谨慎限定删成过度断言。两者均为候选，[Adkid-Zephyr MIT](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/blob/main/LICENSE)、[Kiterlin MIT](https://github.com/Kiterlin/anti-defensive-writing/blob/main/LICENSE)。 |
| academic-humanizer | [AIScientists-Dev 版](https://github.com/AIScientists-Dev/academic-humanizer) | 编辑学术语气并保留证据强度，不用于绕过披露。[MIT](https://github.com/AIScientists-Dev/academic-humanizer/blob/main/LICENSE) |
| humanize-skill | [ameenmo 版](https://github.com/ameenmo/humanize-skill)、[kru4egucci 同名版](https://github.com/kru4egucci/humanize-skill) | 通用稿件编辑候选，不是论文默认入口；不与 paper-polish 叠加。[ameenmo MIT](https://github.com/ameenmo/humanize-skill/blob/main/LICENSE) · [kru4egucci MIT](https://github.com/kru4egucci/humanize-skill/blob/main/LICENSE) |
| academic-paper-skills | [DELONG-L 版](https://github.com/DELONG-L/Academic-Paper-Skills)、[lishix520 同名版](https://github.com/lishix520/academic-paper-skills) | 前者配套写作、图表和审查，后者侧重策略与写作。同名未确认，图表用途优先参考前者。[DELONG-L MIT](https://github.com/DELONG-L/Academic-Paper-Skills/blob/main/LICENSE) · [lishix520 MIT](https://github.com/lishix520/academic-paper-skills/blob/main/LICENSE) |

**默认流程**：规划 → 文献与证据 → 建模与验证 → 多面板图 → 起草 → 一轮保真润色 → 独立核对。普通 ChatGPT/Gemini 网页聊天需能访问仓库文件；Codex/Antigravity 工作区打开本仓库根目录后，可走项目 Skill 入口。若项目 Skill 没显示，直接读取入口文件。
