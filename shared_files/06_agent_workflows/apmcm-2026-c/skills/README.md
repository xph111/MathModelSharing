# Skill 目录：原项目确认存在与本次新编分开

## 可以直接复用（赛后新编）

- [mathmodel-figure-design](mathmodel-figure-design/SKILL.md)：从主张、输入和独立实验单位出发，选图、统一样式、出图。
- [mathmodel-figure-review](mathmodel-figure-review/SKILL.md)：独立复核结果、图注、版面和复现，不直接更改模型。
- 使用方式：支持 Agent Skill 的项目可将本目录中需要的 Skill 及其引用资料按项目规则放入工作区，保持相对路径；否则把 `SKILL.md` 和手册作为普通文件传给智能体。此处不改全局配置，也不承诺自动加载。

## 在原项目 `.agents/skills/` 中确认入口的技能

| 阶段 | 确认文件名/目录 | 用法与界限 |
| --- | --- | --- |
| 建模总控 | `apmcm-math-modeling`、`apmcm-memory-sync` | 阶段门禁、结果登记和跨对话交接 |
| 选图 | `figure-planner`、`apmcm-award-visuals` | 先做证据板与面板布局；获奖构图法中的中文排版不直接移植到英文稿 |
| 制图 | `scientific-visualization`、`matplotlib`、`nature-figure`（配 `nature-shared`） | 统计图、样式实现、矢量导出 |
| 看图与统计 | `paper-figures-tables`、`stats-reporting-audit` | 验证分母、误差条、引用、图表与正文一致 |
| 写作排版 | `mcm-paper-writing-en`、`latex-paper-en`、`academic-humanizer`、`paper-polish` | 英文表述、可读性和编译，不修改实证含义 |
| 文章检查 | `citation-management`、`bzd-symbol-notation-checker`、`bzd-model-solution-checker` | 文献、符号、数学模型和方案审阅 |

此表证明文件存在，不证明每个 Skill 都在竞赛执行中调用。未镜像外部技能的实现或素材；从原有合法安装或已核对许可的上游取得，保留所需依赖与声明。
