---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.39999v1"
published: "2026-12-23T21:30:02Z"
age_days: 3
score: 31
created: 2026-12-27
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing

> [!summary] 这篇论文到底做了什么（基于摘要）
> BudgetMix 帮机器人训练团队决定下一轮该花钱采哪些示范。它根据前几轮的实际进步，预测不同数据组合能让各项任务提高多少，再结合采集价格分配预算，目标是用尽可能少的总花费让所有任务达标。

## 问题

训练同一个策略做多项任务时，有的任务学得快，有的很早就停滞。不同熟练度的示范者、仿真环境和真机环境，采集成本也不一样。平均采数据可能让已经达标的任务继续消耗预算，而最难达标的任务始终缺少有效示范。每轮又有花费上限，无法一次试遍所有组合。

### 用一个例子理解

理解用例（非论文实验）：机器人要同时学会开抽屉和摆杯子。仿真开抽屉示范便宜，但开抽屉已经达标。系统比较几种采集方案，预计增加真人摆杯示范更有帮助，于是把更多预算分给它。训练后再用两项任务的新成绩调整下一轮分配。

## 创新点或方法

常规做法是采一批示范、更新策略、测成功率，然后再决定下一批。BudgetMix 在采集前加了一步预测。它用一个代理模型估计候选数据组合会怎样改变各项任务的成功率，结合每种来源的价格，在本轮预算内选择组合。实际训练和评测结束后，再用观察到的变化修正预测。这个循环发生在策略训练期间，摘要未描述部署时需要额外运行预算分配模型。

### 方法如何工作

1. 列出各任务的达标线、现有成功率和各来源单价，确定还差多少以及本轮买得起什么。
2. 用代理模型预测候选组合对各任务的影响，提前比较不同花法的收益。
3. 选出预算内的示范组合，实际采集并更新同一个机器人策略。
4. 重新评测各任务，用实测变化修正代理模型，为下一轮分配提供依据，直到所有任务达标。

### 必要术语

- 爬坡式迭代（hill climbing）：反复采集、训练、评测，逐轮改进策略；每一轮都要重新决定钱花在哪里。
- 代理模型：用已有观测估计昂贵实验结果的预测器；这里省去为每个候选组合都实际采集和训练的开销。
- 累计采集成本：从开始到所有任务达标，历轮购买或录制示范的总花费；它是本文要降低的指标。

## 证据

摘要报告，实验覆盖 5 种仿真设置和实体 Unitree G1 人形机器人，涉及行为克隆策略、扩散策略和 VLA 模型。以所有任务均达到各自成功率目标为条件，累计数据采集成本最多减少一半。摘要把均匀采集列为低效做法，但未交代最大降幅对应的具体基线、策略和环境，也未分别列出真机与仿真的节省比例。

## 局限

我会重点核查早期预测出错时算法怎样纠正。如果某个来源起初被低估，之后又很少被选中，模型可能一直得不到修正判断的数据。另外，摘要报告的是采集成本，无法据此判断反复训练和评测后的总开销。

- **判断**：如果数据需要分多轮购买或录制，值得细读选配规则和逐轮成本曲线，尤其要看它在预算很小、评测有噪声时如何决定下一轮。

## 研究关联

这里很实用的做法，是为每轮采集同时记下各来源花费和各任务成功率变化。即使某类示范单条很便宜，只要它对仍未达标的任务帮助很小，继续大量购买也可能更贵。

### 下一步读哪里

先查代理模型如何表示已有数据和候选新增数据，再看算法如何探索不熟悉的来源。实验部分重点核对不同方法是否使用相同达标条件、每轮预算及采集价格，并单独看 G1 的结果。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/What Should We Collect Next Budget-Aware Data Mixture Allocation for Policy Hill.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot policies are often improved through hill climbing, an iterative process of collecting new demonstration data, updating the policy, and evaluating it. Each hill-climbing step typically has a limited collection budget, and some demonstrations cost substantially more to obtain than others. Collecting data uniformly across available demonstration sources can be inefficient. Sources may differ in task type, demonstrator proficiency, or collection environment (simulation vs. real world). Tasks may improve at different rates and plateau at different performance levels, while demonstration sources vary in their collection costs and learning benefits. We study how to allocate each hill-climbing step's budget to collect a mixture of demonstrations from available sources so that a single policy meets all task-specific success targets at the lowest cumulative collection cost. We propose Budget-Aware Adaptive Data Mixture (BudgetMix), which uses a surrogate model to actively predict how candidate demonstration mixtures affect success rates across tasks. BudgetMix uses these predictions and source-specific collection costs to adapt the demonstration mixture over successive hill-climbing steps under a per-step budget constraint, updating the surrogate as changes in task success rates become observable. Across five simulated settings and a physical Unitree G1 humanoid, experiments with behavioral cloning policies, diffusion policies, and vision-language-action (VLA) models show that BudgetMix reduces cumulative data collection cost by up to half while meeting all task success targets.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.39999v1
- Authors: Xinyuan Liu, Ransalu Senanayake
- Published: 2026-12-23T21:30:02Z
- Age days: 3

</details>
