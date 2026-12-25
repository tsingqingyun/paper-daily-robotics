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
url: "https://arxiv.org/abs/2608.30880"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-25
concepts: ["世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Zeva: In-Context Causal Learning for Generalizable Embodied Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> Zeva 让机器人记住自己做了什么、环境随后发生了什么，并在下次行动前找回相关经历。即使策略模型的参数完全冻结，机器人也能利用刚刚获得的物理经验调整动作。

## 问题

预训练可以教会机器人常见的操作方式，却很难覆盖部署时遇到的全部物理条件。例如，外观相似的两个抽屉可能需要完全不同的拉力。机器人第一次尝试后已经获得了有关当前物体的新信息，但如果策略无法利用这次经历，下一次仍可能重复同样的错误。

### 用一个例子理解

理解用例（非论文实验）：机器人尝试推开一扇阻力较大的滑门，执行一次向右推动后，门只移动了很小的距离。系统把推动动作和实际位移一起存入记忆。再次面对这扇门时，策略读到刚才的经历，据此调整下一次推动动作，随后继续记录新的结果。

## 创新点或方法

Zeva 把机器人实际执行的动作与随之发生的状态变化配对，交给因果交互提取器编码，形成可保存的交互信息。这些信息进入具有两种时间尺度的记忆。之后每次准备行动时，系统检索相关经历，把它们作为额外上下文输入冻结的策略。部署期间改变的是可供决策使用的经验，策略参数无需梯度更新。摘要没有说明提取器如何训练、两类记忆如何分工，以及检索依据是什么。

### 方法如何工作

1. 记录机器人刚执行的动作和环境随后的状态变化，得到一次可供学习的交互经历。
2. 用交互提取器将动作与后果编码在一起，使记忆能够反映这种操作实际产生了什么效果。
3. 将交互信息存入两种时间尺度的记忆，供后续决策检索。摘要只说明到此，未给出具体保留和更新规则。
4. 在下一次决策前取回相关经历，将其作为上下文交给冻结策略，使当前动作能够受过去经验影响。

### 必要术语

- 上下文学习：通过改变模型当前读到的信息来调整行为，本文用机器人自己的交互经历提供这些信息。
- 因果交互信号：作者对动作及其引起的状态变化的联合表示所用的名称，用于记录操作产生的实际效果。
- 双时间尺度记忆：按两种时间尺度管理经验的存储机制，用于为之后的行动保留可检索的信息。
- 冻结策略：部署时不更新决策模型的参数，因此可以单独考察新增交互经验带来的行为变化。

## 证据

摘要报告了仿真和真机操作实验，称 Zeva 在所比较的前沿视觉语言动作模型与世界动作模型中表现最好。随着交互经验积累，成功率继续上升，获得的经验还可以跨任务使用。这些结果支持冻结策略也能利用部署经验改善后续行为。摘要未列出任务名称、基线型号、成功率数值、经验积累曲线或跨任务划分，因此目前无法判断需要多少次交互、改善幅度有多大。

## 局限

作者把提取结果称为因果交互信号，但动作之后观察到的变化也可能受外部扰动影响。摘要没有说明如何排除这些因素。我还会核查成功率随经验上升的实验是否控制了任务顺序与难度，以及错误或过时的记忆何时会被淘汰。

- **判断**：值得精读交互信息的表示与检索机制，特别是跨任务实验，它最能检验系统保存的经验究竟有多具体、又能复用到多远。

## 研究关联

设计机器人记忆时，可以优先保存动作与后果之间的对应关系。例如，仅记住抽屉没有打开，无法直接说明下一步该怎么改。再记下当时的拉动方向、幅度和实际位移，就能为后续决策提供更具体的依据。这种经验也可能比完整任务记录更容易跨任务复用。

### 下一步读哪里

先查状态变化如何从观察中提取，以及动作和后果如何对齐。再看短期与长期记忆各自保存什么，是否有去掉动作信息、随机检索和清空记忆的对照。跨任务部分重点核查物体和物理条件是否也发生了变化。

- **概念**：世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Zeva In-Context Causal Learning for Generalizable Embodied Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2608.30880v3 Announce Type: replace Abstract: Generalizable embodied manipulation remains difficult to achieve through pretraining alone, due to unseen physical conditions in the real world. We argue that robots need to learn from their own physical interactions on the fly during real-world deployment and use this knowledge to inform subsequent actions. We present Zeva, the first framework that enables in-context learning from a robot's own physical interaction experience while keeping the policy model frozen. Zeva employs a Causal Interaction Extractor to encode an executed action and its induced state change into a causal interaction signal, which is stored in a dual-timescale causal memory. For subsequent actions, relevant causal interaction signals are retrieved from memory and injected into the frozen policy model as context. Experiments in simulation and real-world manipulation demonstrate that Zeva achieves the best performance among the compared frontier VLAs and WAMs and, more importantly, enables self-evolution during deployment without gradient updates. Its success rate continues to improve as the robot accumulates interaction experience. Furthermore, the acquired interaction experience can generalize across tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2608.30880
- Authors: Fu Chen, Xin Ding, Bingjia Huang, Xiangyu Li, Mingju Wang, Jiawei He, Kun Li, Wei Sun, Hao Wu, Yunxin Liu, Zhibo Chen, Ting Cao
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
