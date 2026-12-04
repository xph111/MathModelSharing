# 提示词索引

## GPT / Codex

以下是从 ChatGPT 取回的提示词正文。它们是写给执行智能体的版本，无逐条投递记录时不要标成「Codex 已执行」。

1. [生成项目总纲](gpt-codex/01-master-blueprint.md)：研究模型选择、算法及验证；此阶段不实施求解。
2. [审查与升级 C 题大纲](gpt-codex/02-review-blueprint.md)：查数据、模型、接口、论文逻辑。
3. [按数据审计修订大纲](gpt-codex/03-data-audit-revision.md)：检查传播物理、配对试验、跨题传递与验证。
4. [中文执行、英文出图总提示词](gpt-codex/04-english-paper-visualization.md)：图表体系规划、统计与视觉验收。

## 跨模型可视化流程

本机项目原稿按任务排，不假设每份都在 Gemini、GPT 或 Claude 逐字发送。原稿中若同时要求“更新运行结果”和“不得重跑建模”，执行时先确定是否允许按原模型重现；未经授权不改模型、数据口径或训练逻辑。历史图数配额是当时交接要求，不是长期规则。

- [全局交接总纲](visualization/00-global-handoff.md)
- [Pre：预处理与全局样式](visualization/01-preprocessing.md)
- [Q1：声学特征与分类](visualization/02-q1-acoustics.md)
- [Q2：传播与范围](visualization/03-q2-propagation.md)
- [Q3：回放响应与时延](visualization/04-q3-playback.md)
- [Q4：综合推断与情景模拟（新编）](visualization/05-q4-reconstructed.md)
- [现有图表重构指令](visualization/06-figure-redesign.md)
- [本机存档的英文可视化总提示词](visualization/07-english-master-draft.md)

开始前提供：确认版结果目录、当前论文/大纲、输入文件与独立实验单位、目标版芯宽度。若没有共享样式脚本或旧交接文档，先用 [实战手册](../visualization/PLAYBOOK.md) 冻结替代样式，并把缺少的引用列入交接。
