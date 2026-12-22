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
url: "https://arxiv.org/abs/2603.05117"
published: "Mon, 21 Dec 2026 00:00:00 -0500"
age_days: 0
score: 34
created: 2026-12-22
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# SeedPolicy: Horizon Scaling via Self-Evolving Diffusion Policy for Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> SeedPolicy 给扩散策略加了一份随时间更新的记忆。它用 SEGA 模块选择哪些历史信息值得留下，让机器人做长程操作时能利用早先发生的事情，同时避免把越来越多的原始观测一起塞给策略。

## 问题

模仿学习可以让机器人从专家示范中学习操作，但长任务常常需要知道之前做过什么。比如当前画面看不到刚刚放下的零件，下一步却取决于它放在哪里。扩散策略能学习多种合理的专家动作，但作者发现，直接增加堆叠的历史观测长度，表现反而会下降。如何有效利用较早的信息，成了延长任务时间跨度的瓶颈。

### 用一个例子理解

理解用例（非论文实验）：机器人需要先把红色零件放入左侧盒子，再转身取盖子，最后回去盖好对应的盒子。拿盖子时原来的盒子已经离开视野，SEGA 可以在内部状态中保留先前的放置位置。策略结合这份记忆和当前画面生成返回左侧盖盒的动作。

## 创新点或方法

SeedPolicy 在扩散策略中加入自演化门控注意力模块 SEGA。每次收到新观测，它结合上一时刻留下的内部状态，有选择地更新其中的信息。过去的许多帧由此被压缩成一份持续变化的表示，供扩散策略生成动作时使用。训练仍属于从专家示范学习的模仿学习，推理时则需要随着新观测递推记忆。摘要未说明门控计算公式、训练序列如何截取及记忆如何初始化。

### 方法如何工作

1. 从专家示范的连续观测中读取当前时刻的信息，为学习这一时刻应该采取的动作提供依据。
2. 将新信息与此前保留的内部状态结合，通过门控注意力筛选需要更新和继续保留的内容。
3. 得到新的紧凑状态，让较早的任务进展能够跨越多个时间步影响当前决策。
4. 扩散策略利用包含历史信息的条件生成动作，下一次接收观测时继续更新状态，从而持续利用此前的操作经历。

### 必要术语

- 观测时间窗口（Observation Horizon）：每次决策直接输入多少个时刻的观测；本文研究为什么简单扩大这个窗口会遇到困难。
- 门控注意力（Gated Attention）：选择关注哪些信息，并控制它们对记忆更新的影响；SEGA 用它过滤无关历史。
- 潜在状态（Latent State）：模型内部保存的压缩信息；本文让它随时间递推，承载此前的任务进展。
- 扩散策略（DP）：通过逐步去噪生成机器人动作的策略；SeedPolicy 在它的基础上加入持续更新的时间信息。

## 证据

在 RoboTwin 2.0 的 50 项操作任务上，作者报告 SeedPolicy 超过普通扩散策略及其他模仿学习基线。对 CNN 和 Transformer 两种骨干的结果取平均，相比普通扩散策略，干净设置下相对提升 36.8%，随机化困难设置下相对提升 169%（摘要）。在干净设置下，它还超过了拥有 12 亿参数的 RDT，参数量少一到两个数量级（摘要）。这些数字是相对增幅，摘要未给绝对成绩。

## 局限

困难设置下的相对提升很大，但没有基线绝对值，无法判断最终达到了多高的任务完成水平。还要核查收益是否集中在确实需要历史信息的任务上。摘要提供的是基准结果，不能据此推断真机稳定性。

- **判断**：建议精读 SEGA 的状态更新公式和历史长度实验，它们最能解释这份记忆究竟保留了什么，以及什么时候值得采用。

## 研究关联

设计长程策略时，可以把输入窗口长度和有效记忆长度分开考虑。若过去只有少数关键事件会影响当前动作，值得尝试让模型逐步更新压缩记忆，再与直接增加历史帧数的方案比较。

### 下一步读哪里

先看 SEGA 如何决定保留旧状态或写入新信息，再检查相同骨干、相近计算预算下，不同观测窗口长度的表现。尤其要找随机化设置的绝对成绩、逐任务结果，以及记忆被清空后性能如何变化。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-22/SeedPolicy Horizon Scaling via Self-Evolving Diffusion Policy for Robot Manipula.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2603.05117v5 Announce Type: replace Abstract: Imitation Learning (IL) enables robots to acquire manipulation skills from expert demonstrations. Diffusion Policy (DP) models multi-modal expert behaviors but degrades when naively increasing stacked observation horizons, limiting long-horizon manipulation. We propose Self-Evolving Gated Attention (SEGA), a temporal module that maintains a time-evolving latent state via gated attention, enabling efficient recurrent updates that accumulate long-term context into a compact latent representation while filtering irrelevant temporal information. Integrating SEGA into DP yields Self-Evolving Diffusion Policy (SeedPolicy), which resolves the temporal modeling bottleneck and extends the effective temporal horizon with moderate overhead. On the RoboTwin 2.0 benchmark with 50 manipulation tasks, SeedPolicy outperforms DP and other IL baselines. Averaged across both CNN and Transformer backbones, SeedPolicy achieves 36.8% relative improvement in clean settings and 169% relative improvement in randomized challenging settings over the DP. Compared to vision-language-action models such as RDT with 1.2B parameters, SeedPolicy achieves stronger performance in the clean setting with one to two orders of magnitude fewer parameters, demonstrating strong efficiency. These results establish SeedPolicy as a state-of-the-art imitation learning method for long-horizon robotic manipulation. Code is available at: https://github.com/Youqiang-Gui/SeedPolicy.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2603.05117
- Authors: Youqiang Gui, Yuxuan Zhou, Shen Cheng, Xinyang Yuan, Haoqiang Fan, Peng Cheng, Shuaicheng Liu
- Published: Mon, 21 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
