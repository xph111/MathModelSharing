---
name: mathmodel-review-repro
description: Independently audit a mathematical modeling project and paper (数模审稿、复现、论文验收、数据泄漏、灵敏度、图表核验). Verify claims against data and code, exercise baseline and critical edge cases, and produce a prioritized findings report.
---

# 数模独立复核

1. 从题目要求和关键主张倒查：公式、数据表、运行命令、环境、结果表、图注，每项能落到文件和版本。标记无法核验的私有或缺失输入，不猜测。
2. 在隔离工作目录重跑至少一个基线、一个关键结论、一个边界或扰动场景；核对单位、独立样本、约束、信息泄漏、缺失与随机性。无法重跑时说明查看的是静态记录。
3. 对统计结论核对分析单位、分母、效应量和区间或多重比较；算法优越性需同切分/资源/指标对照；优化解需校验可行并区分上界、启发式解和证得最优。
4. 抽查数据点和多个汇总值在源表、成图、正文是否一致。按最终版芯复查图文；区分实验、估计和情景。核对参考文献和官方交付规则，不代替作者提交。
5. 报告格式：`严重度 | 具体位置 | 观测证据 | 影响 | 最小修复 | 复查状态`。优先报告可能改变结论和阻止复现的项。