# 📋 云端共享文件极简索引清单 (Token-Saving Manifest)

> **🤖 【所有 AI Agent / 大模型必读协议】**：
> 1. **严禁直接全文通读 `shared_files/` 下的所有文件或大压缩包**，以免迅速消耗海量 Context Token。
> 2. **两阶段检索流程**：Agent 需要取用共享资料时先读本清单（100 行以内）；选工作流看[仓库 Skill 任务目录](../SKILL_ROUTER.md)。先通过下表的【用途与摘要】定位到具体目标文件后，**仅按需加载单个目标文件**。
> 3. **写入契约**：任何模型或人类在写入/上传新文件到 `shared_files/` 时，**必须在下方表格追加或更新一行记录**，说明文件用途。

---

## 🗂️ 共享文件索引总表

| 相对路径 (位于 shared_files/) | 分类模块 | 上传者 / 模型 | 格式/大小 | 核心用途与内容摘要 (30字内) | 关键依赖 / 关联任务 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `test.md` | 测试验证 | Devin | Markdown (1KB) | 验证跨 Agent 管道与协同通信链路 | 无 |
| `01_raw_data/` | 原始数据 | - | 目录 | 存放赛题原始附件、数据压缩包（只读） | 全赛题 |
| `02_processed_data/` | 清洗数据 | - | 目录 | 存放清洗、插值、特征工程后的干净数据集 | 建模算法 |
| `03_code_scripts/` | 算法代码 | - | 目录 | 存放求解器、算法脚本与核心计算模型 | 问题一/二/三求解 |
| `04_results_figures/` | 结果图表 | - | 目录 | 存放求解输出的指标结果、高分辨率矢量图 | 论文排版 |
| `05_paper_docs/` | 论文材料 | - | 目录 | 存放论文草稿、LaTeX 源码片段与结论摘要 | 论文写作 |
| `06_agent_workflows/apmcm-2026-c/prompts/gpt-codex/01-master-blueprint.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/gpt-codex/02-review-blueprint.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/gpt-codex/03-data-audit-revision.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/gpt-codex/04-english-paper-visualization.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/README.md` | 提示词 | Dot 归档 | Markdown | GPT 与跨模型提示词路线 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/00-global-handoff.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/01-preprocessing.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/02-q1-acoustics.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/03-q2-propagation.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/04-q3-playback.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/05-q4-reconstructed.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/06-figure-redesign.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/prompts/visualization/07-english-master-draft.md` | 提示词 | Dot 归档 | Markdown | 2026 C 题分阶段提示词 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/PROVENANCE.md` | 项目归档 | Dot 归档 | Markdown | 模型归属、证据和缺件 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/README.md` | 项目归档 | Dot 归档 | Markdown | 归档入口与阅读顺序 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/skills/mathmodel-figure-design/SKILL.md` | 技能 | Dot 归档 | Markdown | 图表设计可复用 Skill | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/skills/mathmodel-figure-review/SKILL.md` | 技能 | Dot 归档 | Markdown | 独立看图验收 Skill | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/skills/README.md` | 技能 | Dot 归档 | Markdown | 原项目 Skill 索引和分工 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/visualization/PLAYBOOK.md` | 可视化 | Dot 归档 | Markdown | 选图、配色和排版方法 | APMCM 2026 C |
| `06_agent_workflows/apmcm-2026-c/visualization/QA.md` | 可视化 | Dot 归档 | Markdown | 科研图验收与交接清单 | APMCM 2026 C |
| `06_agent_workflows/general/README.md` | 通用数模 | Dot | Markdown | 数模通用入口和技能导航 | 无赛事绑定 |
| `06_agent_workflows/general/PROMPTS.md` | 通用数模 | Dot | Markdown | 通用总纲、出图与审查提示词 | 无赛事绑定 |
| `06_agent_workflows/general/VISUALIZATION.md` | 通用数模 | Dot | Markdown | 按题型设计科研图 | 无赛事绑定 |
| `06_agent_workflows/general/UPSTREAM.md` | 通用数模 | Dot | Markdown | 外部技能版本、许可与依赖 | 无赛事绑定 |
| `06_agent_workflows/general/RESEARCH_SKILLS.md` | 通用数模 | Dot | Markdown | 科研技能、论文润色、图表导航 | 无赛事绑定 |

---

## ✍️ 新增文件登记模板（上传时直接追加到上方表格末尾）

```markdown
| `子目录/文件名.ext` | 分类名称 | 你的名字/模型名 | 大小估算 | 一句话说明这个文件解决什么问题、包含什么数据 | 关联哪个问题或脚本 |
```
