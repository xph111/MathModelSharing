---
name: mathmodel-figure-review
description: Independently audit mathematical modeling figures against source tables, uncertainty methods, captions, final page dimensions and reproducibility.
---

# 数模论文图表复核

1. 不从成图反推研究结论。先读源表、模型版本、正文论点，再逐面板对标；用 [验收与交接表](../../visualization/QA.md)。
2. 优先发现会反转结论的错误：混用分母、错把相关当声压、重复测量按独立行算、跨场景改色尺、把模拟当观测。
3. 对每个关键区间或阈值按原方法核验；无法重跑标明原因并保留复现命令。不要把外观审稿当成统计验证。
4. 在最终论文版芯复查字号、符号、裁切、图例、色盲可辨性，逐条对齐英文图注。
5. 输出编号、问题级别（阻塞/重要/可选）、证据、最小修复和复查状态。未经授权不改模型、数据或论文结论。
