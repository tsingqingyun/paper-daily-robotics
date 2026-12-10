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
url: "https://arxiv.org/abs/2612.13645v1"
published: "2026-12-08T18:28:55Z"
age_days: 1
score: 34
created: 2026-12-10
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> Weights-based SAE Steering 想让同一个机器人策略在推理时执行得更快。它用稀疏自编码器拆分权重里混在一起的特征，再增强与“快”有关的权重成分。

## 问题

VLA 把图像和指令变成机器人动作，但从最终动作很难追溯哪些模型成分控制了速度等行为。机器人数据又少，依赖额外行为数据的解释方法受限。论文把提示词和已有的权重引导方法作为对照，追问能否直接调节目标概念，以及调节后任务还能否完成。摘要没有交代这些对照具体在哪些任务上失灵。

### 用一个例子理解

理解用例（非论文实验）：输入相机画面和“把杯子放到托盘上”的指令。先在权重表示中选出假定与“快”相关的成分，设定增强幅度，再让修改后的策略输出机械臂动作。比较完成用时和杯子是否放稳，看看缩短时间时任务结果有没有变化。

## 创新点或方法

提示词通过改变模型输入来传达“快一点”，激活引导则在前向计算中改中间数值。本文把干预放到权重上：用 SAE 表示原本可能同时承载多个概念的权重向量，找到目标概念对应的成分，再调整增强幅度。这样做的动机是尽量少牵动无关行为。摘要称方法无需额外训练数据，但没有说明 SAE 的拟合流程、目标成分怎样选出，或修改施加在哪些层。推理时由改过权重的策略生成动作。

### 方法如何工作

1. 把选定的模型权重向量交给 SAE 表示，得到可分别调节的成分。
2. 定位与目标概念相关的成分并设定增强幅度。摘要只说明到此，具体筛选规则需核查。
3. 让修改后的策略根据原任务输入输出动作，用执行时间和任务成功共同判断干预效果。

### 必要术语

- 稀疏自编码器：用少数活跃成分重建输入的模型，在这里用来拆解权重表示。
- 权重空间引导：调整模型参数来影响输出，在这里让干预作用于后续动作生成。

## 证据

摘要在 OpenVLA-Libero10 的 LIBERO-10 长程任务上比较提示词和已有权重空间引导方法，关注执行时间与任务成功。对“fast”概念，作者报告执行时间缩短 0.5–1.42 秒，某些引导强度下成功率也提高。摘要未列出各任务的基准用时、逐项对照成绩或成功率增幅。这些结果支持该基准下“快”可以被调节，其他概念和真机效果仍需单独检验。

## 局限

作者观察到不同概念的可控性有不对称现象，摘要没有展开具体表现。我会核查总执行时间缩短究竟对应哪些动作变化，并看重复试验能否区分稳定收益和任务波动。现有证据来自 LIBERO-10 仿真，无法据此判断真实机械臂的速度和安全余量。

- **判断**：值得读到权重成分的选择方法和各强度的实验结果，判断“快”能否预测性地调节。

## 研究关联

如果希望调一个行为而保留同一个策略，值得把干预强度当成实验变量，同时记录行为指标和任务成功。这样才能看出有没有同时获得速度和成功率的区间，以及这个区间能否跨任务复用。

### 下一步读哪里

先查 SAE 使用哪些权重、目标成分如何确认，再看对照是否使用相同初始状态与试验预算。结果中重点核查总用时的定义，以及各强度下速度和成功率是否一起报告。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/Controlling Robot Behavior at Inference Time Weights-based SAE Steering in Visio.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Using OpenVLA-Libero10 on long-horizon tasks, we first benchmark prompt based and prior weight space steering baselines. Our proposed SAE based steering reduces execution time by 0.5-1.42 seconds and improves task success at certain steering strengths on LIBERO-10 for the concept "fast". Our work establishes the effectiveness of SAE-based weight-space steering framework for VLA models and surfaces fundamental asymmetries in concept controllability, offering key insights for safe, interpretable robot deployment. Code: https://github.com/sweta-98/RSAI_VLA_interp

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13645v1
- Authors: Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, Likhit Bhogadi, Ronit Jalihal, Hemang Jain, Ponnurangam Kumaraguru
- Published: 2026-12-08T18:28:55Z
- Age days: 1

</details>
