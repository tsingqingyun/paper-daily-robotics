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
url: "https://arxiv.org/abs/2612.05148v1"
published: "2026-12-03T07:25:48Z"
age_days: 2
score: 35
created: 2026-12-06
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning

> [!summary] 这篇论文到底做了什么（基于摘要）
> CARE-VLA 让规划器在决定下一步时，查过去相似情境里做过的单步动作以及结果。它把相关且互有差异的记录压进一张 Memory Card，直接交给原规划器使用。

## 问题

外部规划器要为冻结的机器人控制策略挑选接下来执行的动作。整段任务记忆里可能有很多与当前一步无关的内容，只按任务名称或视觉相似度查找，也可能反复找到同一种下一步，让有用的替代选项被淹没。

### 用一个例子理解

理解用例（非论文实验）：目标是把杯子放进柜子，当前画面里门半开。系统检索历史上门半开且杯子待放的步骤，将继续开门和直接伸手放杯的前后观察与结果写进卡片。规划器据此选择下一条基本动作，再交给控制策略执行。

## 创新点或方法

CARE-VLA 无需额外训练。它用只读的多模态经验库，将每次基本动作与之前的执行情境、结果及动作前后的观察关联起来。推理时，每到一个决策边界，先筛出执行情境相容的记录，再合并任务与情境排序、视觉排序。选入卡片的记录覆盖不同的后续动作，并来自不同回合。规划器把卡片和原有上下文一起读进去，规划器和 VLA 的参数都保持冻结。摘要未说明兼容规则和排序融合的具体算法。

### 方法如何工作

1. 把历史轨迹切成单步，把每步的前情、观察和后果放在同一条记录里，便于按当前决定查询。
2. 根据当前执行情境做过滤，再按任务、情境和画面挑近邻，缩小候选范围。
3. 从不同回合选取覆盖不同下一步的记录，减少重复证据占用卡片空间。
4. 在当前决策点把卡片加入原上下文，让规划器用这些记录选择下一步。

### 必要术语

- 基本动作：规划器能交给控制策略执行的一步操作；本文按这个单位存取经验。
- 决策边界：系统需要重新选择下一步的时刻；本文在这里执行检索。
- Memory Card：随当前决策递交的一小段检索结果；本文用它把已有执行经验提供给规划器。

## 证据

摘要报告，LIBERO-Pro 和 RoboTwin C2R 的成功率分别为 80.3% 和 61.6%，比采用对应 Codex 规划器的已发表 Harness VLA 结果分别高 8.1 和 3.6 个百分点。LIBERO-Pro 上，两种方法都完成的回合中，平均基本动作执行次数减少 8.9%。这些结果支持整套检索做法在两套基准中的表现，动作次数的比较只覆盖共同成功的子集。

## 局限

摘要未交代 RoboTwin C2R 的结果对应仿真还是真机，也未说明两边执行预算和评测条件是否完全对齐。我会核查收益有多少来自切成单步、有多少来自情境过滤或多样性选择。整套方法与已发表基线的差距无法单独回答这些归因问题。

- **判断**：值得读到经验库的字段、过滤规则和基线对齐条件，这三处决定方法能否复用，也决定增益应如何解释。

## 研究关联

做执行记忆时，可以按规划器实际要做的决策来切分日志。只要能拿到动作前后的观察和执行结果，就能让规划器同时看到眼前相似之处与过去行动的后果。

### 下一步读哪里

查经验库来自哪些回合、是否与测试任务有重叠、相容性怎样判断，以及 Memory Card 如何表达执行结果。再看基线预算、各检索步骤的消融和每次决策的检索耗时。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/CARE-VLA Context-Aware Retrieval of Execution Experience for Agentic VLA Plannin.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Agentic vision-language-action (VLA) systems use external planners and execution memories to support frozen control policies. However, task- or episode-level memories do not directly align with local planning decisions, and irrelevant or redundant experience can distract the planner. We propose CARE-VLA, a training-free framework for context-aware retrieval of step-level execution experience. Its read-only multimodal bank links each primitive execution to its preceding context, outcome, and before-after observations, allowing local evidence to be retrieved across tasks and episodes. At each decision boundary, CARE-VLA filters records by execution-context compatibility, fuses task-and-context and visual rankings, and selects evidence with diverse next primitives and distinct source episodes. A compact Memory Card supplements the planner's original context without updating planner or VLA parameters. On LIBERO-Pro and RoboTwin C2R, CARE-VLA achieves success rates of 80.3% and 61.6%, exceeding the published Harness VLA results with the corresponding Codex planners by 8.1 and 3.6 percentage points. On LIBERO-Pro episodes successfully completed by both methods, it reduces average primitive executions by 8.9%. These results support step-level experience retrieval for improving frozen agentic VLA planning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05148v1
- Authors: Wei Wang, Lei Jia, Yang Luo, Jingyu Sun, Wentao Bu, EreJin, Guang Dai, Jingdong Wang, Mengmeng Wang
- Published: 2026-12-03T07:25:48Z
- Age days: 2

</details>
