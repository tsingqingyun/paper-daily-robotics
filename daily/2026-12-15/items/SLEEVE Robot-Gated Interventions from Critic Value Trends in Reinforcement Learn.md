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
url: "https://arxiv.org/abs/2612.18798v1"
published: "2026-12-11T16:35:06Z"
age_days: 3
score: 31
created: 2026-12-15
concepts: ["机器人学习", "具身智能评测与基准"]
---

# SLEEVE: Robot-Gated Interventions from Critic Value Trends in Reinforcement Learning

> [!summary] 这篇论文到底做了什么（基于摘要）
> SLEEVE 让训练中的机器人观察自己最近一段时间的动作评分。如果评分没有上升，就主动请人接手，直接复用强化学习已有的价值网络。

## 问题

从示范出发训练真机策略时，机器人可能长时间重复无效动作，例如在装配口附近来回试探。人可以临时接手，把机器人带过难点，再让它自己完成后续操作。但由人决定何时介入，就得一直盯着训练。已有的机器人主动求助方法多为模仿学习设计，有些还需要额外训练一个判断何时求助的模型。

### 用一个例子理解

理解用例（非论文实验）：机械臂反复尝试插入接头。最近一段动作的 Q 值先持续上升，随后在接头边缘摩擦时走平。系统请求帮助，操作员调整接头角度后交还控制权，策略继续尝试插入。

## 创新点或方法

SLEEVE 利用强化学习本来就在计算的 Q 值，观察策略最近选择的动作是否越来越有希望带来高回报。它在滑动时间窗口内用直线拟合这些评分，斜率小于或等于零就请求人工帮助。这样，即使当前评分还很低，只要持续上升，机器人也可以继续尝试。求助规则无需额外数据或单独训练。摘要讨论的是训练期间的接管，未说明最终部署时是否保留求助机制。

### 方法如何工作

1. 策略每次选择动作时，记录价值网络对当前状态和该动作的评分，得到随时间变化的序列。
2. 保留最近一个窗口的评分并拟合直线，用斜率概括这段时间的变化方向。
3. 斜率为正就继续自主探索，斜率非正则请求人工接管，避免长时间停留在可能无效的尝试中。
4. 操作员帮助机器人取得进展后交回控制权，让策略继续训练。摘要未说明具体交还判据。

### 必要术语

- Critic：估计策略未来能获得多少回报的网络；在这里兼任求助判断的信息来源。
- Q 值：在当前状态采取某个动作后预计能获得的累计回报；SLEEVE 观察它近期是否上升。
- 滑动窗口：每次加入新记录并移走旧记录的一段近期历史；决定系统用多长时间判断进展。

## 证据

摘要报告，实验覆盖 4 个 robosuite 仿真任务和 2 个真机装配任务。按任务成功率比较，除 1 个任务外，SLEEVE 均达到或超过由人决定接管时机的微调方法。作者还分别考察了介入时机、持续时间和必要性，但摘要未给出各任务成功率、例外任务及消融结果，也没有量化节省了多少人工时间。

## 局限

Q 值估计的是预期回报，和物理进度并不总是一致。例如为了重新对准而暂时后退，评分也可能下降。我会特别关注训练早期价值网络还不准时的误报，以及频繁请求是否抵消了减少盯场带来的收益。

- **判断**：值得先读懂判据，再细看介入时机消融和表现落后的那个任务，它们最能说明什么时候可以相信这条趋势线。

## 研究关联

判断机器人是否卡住，可以先检查已有评分的变化方向。这个思路尤其适合不同阶段评分差异很大、很难统一设定绝对求助阈值的任务，值得作为低成本基线。

### 下一步读哪里

优先核查窗口长度怎么选、接管何时结束、人工操作如何进入训练数据。再对照成功率、求助次数、累计接管时长和操作员等待时间，判断实际节省了哪部分劳动。

- **概念**：机器人学习 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/SLEEVE Robot-Gated Interventions from Critic Value Trends in Reinforcement Learn.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

In reinforcement learning (RL) from demonstrations, training a policy on a real robot often involves unproductive exploration in parts of the state space. One way to mitigate this problem is through human intervention. An operator can take over mid-episode to help the robot make progress, then return control to the policy to complete the task. Such interventions can be human-gated, where the operator decides when to step in, or robot-gated, where the robot decides when to ask for help. Human gating requires the operator to watch the entire training run, whereas robot gating requires attention only when an intervention is requested. Most existing robot-gated methods have been developed for imitation learning (IL), or use a separate model to decide when to intervene. We propose SLEEVE (SLopE-based Evaluation of Value Estimates), a robot-gated method that applies linear regression to estimate the temporal trend in the Q-values of the policy's actions over a sliding window. A non-positive slope triggers a request for human help. The intervention criterion uses the existing RL critic without requiring a separate model or additional training data. Across four simulated robosuite tasks and two real-world assembly tasks, SLEEVE matches or exceeds the success rate of human-gated fine-tuning on all but one task. We ablate intervention timing, duration, and necessity, showing how each affects learning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18798v1
- Authors: Karyna Volokhatiuk, Miguel Angel Rogel Garcia, Nicholas A. Rhinehart, Jonathan Kelly
- Published: 2026-12-11T16:35:06Z
- Age days: 3

</details>
