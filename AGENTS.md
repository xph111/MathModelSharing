# MathModelSharing：智能体入口

- 做数模任务先确认用户目标、赛题、赛制与交付语言。当前竞赛的官方规则优先；历史案例不是现行规则。演练与正式参赛分开。
- 按任务只加载下表命中的 Skill；不全量读取仓库。任何共享数据或成果先查 [共享清单](shared_files/MANIFEST.md) 再按路径取用。
- 不支持自动发现时，按表手动读取对应 `SKILL.md`；普通聊天需要能访问仓库文件或由用户上传相应文件。无需从外网安装 Skill 才能读流程。
- 外部 Skill 的脚本、联网示例和依赖安装都不是项目授权；只在用户任务范围及本项目隔离环境内按需执行。不擅自上传赛题资料、队伍信息、数据、代码或稿件至公开仓库或第三方服务。

| 任务 | 先读这个 Skill |
| --- | --- |
| 数模比赛启动、选题、读题、建模总纲、协作与求解 | [mathmodel-contest](.agents/skills/mathmodel-contest/SKILL.md) |
| 选图、重画、科研配色、多面板和图注 | [mathmodel-figure-workflow](.agents/skills/mathmodel-figure-workflow/SKILL.md)，执行画图时按需参考 [scientific-visualization](.agents/skills/scientific-visualization/SKILL.md) |
| 效应量、假设检验、置信区间与统计诊断 | [statistical-analysis](.agents/skills/statistical-analysis/SKILL.md) |
| 科研 Skill、文件计划、查文献、英文论文起草与润色 | [mathmodel-research-companion](.agents/skills/mathmodel-research-companion/SKILL.md) |
| 模型结果独立复核、复现、论文交付自查 | [mathmodel-review-repro](.agents/skills/mathmodel-review-repro/SKILL.md) |

写入 `shared_files/` 时按类归档，更新 [清单](shared_files/MANIFEST.md) 与 [流水账](shared_files/SYNC_LOG.md)。下次比赛从 [通用工具箱](shared_files/06_agent_workflows/general/README.md) 开始；只有需要参考已完成案例时再看 APMCM 2026 C 题。
