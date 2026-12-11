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
url: "https://arxiv.org/abs/2612.15277"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-11
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习"]
---

# Steer-S1: Scaling World-Action Models via Steerability Pretraining

> [!summary] 这篇论文到底做了什么（基于摘要）
> Steer-S1 让外部视觉语言模型告诉机器人做哪一步、碰哪个物体、沿哪里移动，再由学过机器人动作的模型把这些提示变成精细控制。它预先用带这三类提示的示范训练，让模型既能执行引导，也能预测动作之后场景会怎样变。

## 问题

陌生的操作任务既要拆对步骤，也要把机械臂移到合适的位置。摘要指出，视觉语言模型擅长理解任务和长程推理，直接控制机器人却慢且不够精细。世界动作模型和视觉语言动作模型能快速执行从示范中学到的动作，但面对新任务时容易卡在该做什么、该碰谁。

### 用一个例子理解

理解用例（非论文实验）：桌上有两只外形相近的杯子，指令是把靠近盘子的那只放进托盘。外部模型给出当前子任务，框住正确的杯子，并画出末端接近杯子的二维路线。Steer-S1 结合画面生成具体的机械臂动作。这条线提示从哪里接近，控制器负责把提示落实为抓取动作。

## 创新点或方法

Steer-S1 把直接控制改成分工：外部模型指定子任务、目标框和二维末端轨迹，控制模型据此生成动作。训练时，作者用 Steerability Pretraining 将 6,500 小时 SteerData 中的异构示范与这三类信息对齐，再用 Guidance Progress Modeling（GPM）联合预测动作和未来视觉状态。推理时，外部模型可以提供引导，由 Steer-S1 落实。摘要未说明引导何时刷新，也未说明预测的未来状态是否用于在线重规划。

### 方法如何工作

1. 给机器人示范配上子任务、目标框和二维轨迹，让模型在动作记录里看到每种提示实际对应的行为。
2. 用 GPM 联合学习动作与未来视觉状态，让模型在学习如何移动的同时表征场景会如何变化。
3. 部署时由外部视觉语言模型给出当前操作提示，再由 Steer-S1 结合观测生成动作。摘要只说明到这一分工，引导更新时机未交代。

### 必要术语

- 世界动作模型：同时处理动作和未来世界状态的模型；Steer-S1 用它承接高层引导并生成机器人动作。
- 二维末端轨迹：夹爪等机械臂末端在图像平面上的移动路线；它为执行模型提供运动方向。
- GPM：引导进度建模；联合预测动作和未来视觉状态，让模型学习如何推进被引导的目标。

## 证据

摘要报告，随预训练数据量增长，本文方案的下游成功率提高 55 个百分点，标准世界动作模型预训练提高 11 个百分点，具体数据档位和起点未给出。RoboTwin 2.0 仿真总体成功率为 80.1%，随机场景中加入视觉语言引导后提高 13.8 个百分点。摘要还称 RoboDojo 表现领先，相比直接视觉语言控制少用逾 96% 的视觉语言模型 token，单回合最快约为对方耗时的 1/22。真机上，作者报告模型可独立做精细操作，在有引导的复杂推理与上下文学习任务上成功率超过 85%，试次数和任务构成未说明。

## 局限

从摘要还很难判断，扩充数据后多出来的收益分别来自引导标注、数据组成，还是 GPM。随机场景的提升来自仿真对照，真机结果来自另一组任务。要判断哪些收益能跨环境保留，还需核查控制变量和真机对照。

- **判断**：值得细读引导数据的构造和消融，因为三类提示能否稳定地约束控制器，比总成功率更能决定这套分工是否可复用。

## 研究关联

高层引导可以拆成可单独检查的内容。任务选对却抓错对象时，可以先看目标框。对象选对却从错误方向接近时，可以查轨迹提示。这个思路适合高层判断已经可靠、底层也学过相应操作技能的任务。

### 下一步读哪里

先核查同一段示范怎样得到子任务、框和二维轨迹，三者在时间上如何对齐。再查单独去掉其中一种提示或 GPM 时结果怎样，以及数据扩展对照是否使用同一数据子集和下游设置。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/Steer-S1 Scaling World-Action Models via Steerability Pretraining.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.15277v1 Announce Type: new Abstract: Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by using an external VLM to specify what to do, which object to interact with, and how to move. Steer-S1 translates this guidance into precise actions while retaining the efficiency of learned action priors. We enable this capability through Steerability Pretraining on our 6,500-hour SteerData corpus, which aligns heterogeneous robot demonstrations with subtask instructions, target boxes, and 2D end-effector trajectories. We further propose Guidance Progress Modeling (GPM), which jointly predicts actions and future visual states to capture scene dynamics and progress toward the guided objective. As pretraining data scales, downstream success rises by 55 percentage points with our approach versus 11 points with standard WAM pretraining. In simulation, Steer-S1 achieves 80.1% overall success on RoboTwin 2.0 (+13.8 points in randomized scenes via VLM guidance) and leads on RoboDojo while using over 96% fewer VLM tokens and up to $22\times$ less wall-clock time per episode than direct VLM control. In real-world experiments, it performs fine manipulation independently and achieves over 85% success on complex reasoning and in-context learning tasks with VLM guidance.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.15277
- Authors: Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu, Yutong Wang, Jingbo Zhang, Zeyu Huang, He Zhang, Zeming Li, Ping Tan
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
