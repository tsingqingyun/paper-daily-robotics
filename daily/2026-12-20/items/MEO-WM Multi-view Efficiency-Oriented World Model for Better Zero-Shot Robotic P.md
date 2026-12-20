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
url: "https://arxiv.org/abs/2612.29441v1"
published: "2026-12-17T18:59:45Z"
age_days: 2
score: 29
created: 2026-12-20
concepts: ["智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning

> [!summary] 这篇论文到底做了什么（基于摘要）
> MEO-WM 让机器人同时预测多个相机接下来会看到什么，又把预测计算量压到单视角基线以下。它还通过动态调整各视角在规划打分中的权重，让机器人能选出需要先绕路再接近目标的动作。

## 问题

机器人可以先在世界模型里试演候选动作，再执行看起来最有希望的一种。单个相机容易被机械臂或物体遮挡，也难以准确判断三维位置。增加相机有助于补足信息，但规划时需要反复预测许多候选动作的后果，直接把单视角模型扩展到多个视角，计算成本就会迅速累积。另一道难题是，有些操作必须暂时远离目标，眼前看起来最接近目标的动作反而会把机器人带进死角。

### 用一个例子理解

理解用例（非论文实验）：桌上的积木要绕过挡板才能进入目标区。输入俯视图、侧视图和候选推行动作，模型预测每种动作之后两个视角的特征。规划器调整各视角的评分权重，选出先侧移、再绕过挡板、最后推回目标区的路线。

## 创新点或方法

MEO-WM 基于 V-JEPA，在给定动作的条件下，用一个高效预测器联合预测多个相机未来的视觉特征。这样，规划器可以用多视角信息比较动作后果，同时减少反复推演的开销。作者还设计了动态视角加权 DVW，让各相机对规划目标的影响随情况变化，从而允许规划器选择呈 U 形的绕行动作，无需人为指定中间目标。摘要未交代预测器如何节省计算、训练损失或权重更新公式。零样本指执行新任务时不用针对该任务再训练。

### 方法如何工作

1. 将多台相机的观察表示为视觉特征，让不同角度提供互补的空间信息。
2. 给定候选动作，联合预测各视角未来的特征，降低反复推演动作后果的计算负担。
3. 把各视角提供的评价合并成规划目标，由 DVW 动态改变它们的相对影响。
4. 依据调整后的目标比较候选轨迹，使暂时偏离目标的绕行方案也有机会被选中。具体搜索算法摘要未说明。

### 必要术语

- 潜在世界模型：在压缩后的特征空间里预测动作后果；本文用它评估未来观察，无需先生成完整画面。
- FLOPs：一次计算所需的浮点运算次数；本文用它比较预测器的计算量，不能直接换算成运行时间。
- 动态视角加权（DVW）：随情况调整不同相机在规划评分中的分量；本文借此支持需要绕行的操作。

## 证据

据摘要，MEO-WM 的预测器计算量约为直接扩展到三个视角的 V-JEPA-AC 的六分之一，也只有原始单视角 V-JEPA-AC 的一半。作者在仿真与真实机器人环境中报告了较强的规划精度和任务成功率，以及更低的推理延迟。摘要没有给出具体成功率、延迟数值或 DVW 的独立增益。计算量对比明确支持预测器更省算力，实际整套规划系统能快多少仍需看计时结果。

## 局限

预测器的浮点运算量没有覆盖所有相机的特征提取和动作搜索成本。我还会核查 U 形轨迹对相机摆位的依赖，以及不同视角都看不清障碍物时，DVW 是否仍能起作用。

- **判断**：今天最值得深入读的一篇，建议把高效预测器与 DVW 分开看，分别判断它们解决了多少计算成本和规划失败问题。

## 研究关联

遇到绕障失败时，可以先检查规划器怎样给候选轨迹打分。即使世界模型正确预测了绕路的后果，如果某个视角始终主导评分，使暂时远离目标的动作吃亏，规划器仍可能放弃正确路线。动态加权提供了一个可检验的改动。

### 下一步读哪里

先核查联合预测器在哪些计算环节复用了多视角信息，再看计算量统计是否统一了预测时长和输入规模。读 DVW 时，重点追踪一次绕行中权重如何变化，并比较固定权重下同一任务的表现。

- **概念**：智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：29
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/MEO-WM Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic P.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-view Efficiency-Oriented World Model (MEO-WM), an efficient action-conditioned V-JEPA-based world model that jointly predicts future representations of multiple camera views using a computationally efficient predictor architecture. MEO-WM achieves approximately 6x lower predictor FLOPs than a naive three-view extension of V-JEPA-AC baseline, while requiring 2x less predictor computation than the original single-view V-JEPA-AC. Extensive experiments on both simulated and real-world robotic environments demonstrate that MEO-WM maintains strong planning accuracy and task success rates while reducing inference latency. Furthermore, we introduce Dynamic View Weighting (DVW), which adaptively adjusts the relative contributions of individual views to the planning objective to enable non-greedy, U-shaped manipulation trajectories without explicitly specified intermediate subgoals or hierarchical planning. Together, our results demonstrate that MEO-WM can simultaneously improve planning accuracy, computational efficiency, and task-solving capabilities for zero-shot robotic manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.29441v1
- Authors: Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee, Todd C. Hollon, Chiao Liu, Barbara De Salvo, Jieyu Lin
- Published: 2026-12-17T18:59:45Z
- Age days: 2

</details>
