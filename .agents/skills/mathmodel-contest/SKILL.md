---
name: mathmodel-contest
description: Start or coordinate a mathematical modeling contest project (数学建模、数模、选题、审题、总纲、建模、求解、交接; MCM/ICM, CUMCM, APMCM). Map each question to evidence, choose feasible baseline and challenger models, design validation, and hand off reproducible work. Use for contest planning and model execution; not official rule authority.
---

# 通用数模竞赛流程

1. **冻结任务约束**：读正式赛题和官方赛事规则，分别标记模拟/正式、允许使用的工具、截止时区、交付语言与文件。输入不足先登记，不填造事实。
2. **读题成表**：逐问写“目标—决策/估计量—输入和单位—假设—输出—评判—依赖”。把未知量、未测量量和情景参数分别标记。
3. **先做基线**：从可解释且可验证的基线建立端到端产出。再选一个复杂方案并写清预期增益、参数辨识条件、失败阈值、回退方案；不按模型名称堆砌。
4. **先定义验证再求解**：时间数据用时间顺序切分，分组数据按独立组切分，估计与测试隔离；优化问题检查约束、边界、可行性和基准；仿真注明随机误差、稳定性和适用范围。
5. **冻结接口并交接**：记录输入输出字段、单位、独立单元、版本、依赖、脚本入口、参数/随机种子、失败条件，主张能回查到结果文件。
6. **出图与成文**：调用 `mathmodel-figure-workflow`；成果交独立复核 `mathmodel-review-repro`，复核未通过的点不得包装成已证实结论。

主控只生成用户授权阶段的交付。赛题未给齐时可做模板，不捏造数据、不提前开始正式提交。