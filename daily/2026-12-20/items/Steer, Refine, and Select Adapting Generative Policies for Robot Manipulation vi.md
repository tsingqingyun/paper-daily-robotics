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
url: "https://arxiv.org/abs/2612.28005v1"
published: "2026-12-17T06:21:57Z"
age_days: 2
score: 30
created: 2026-12-20
concepts: ["世界模型", "机器人学习", "具身智能评测与基准"]
---

# Steer, Refine, and Select: Adapting Generative Policies for Robot Manipulation via Online RL

> [!summary] 这篇论文到底做了什么（基于摘要）
> 预训练机器人策略有时已经快做对了，却始终给不出真正合适的动作。SRS 冻结原策略，用在线强化学习引导它提出动作、进一步修正动作，最后在原动作和修正版之间做选择。

## 问题

机器人学会基本操作后，往往还需要适应特定任务。继续用示范微调既要收集昂贵的新数据，也容易受示范质量限制。直接用任务奖励训练生成式策略，又面临计算量大、训练不稳定的问题。已有办法会冻结原策略，另外训练一个模块来引导它，但如果成功所需的动作本来就很难由原策略生成，仅仅改变它偏向生成哪些动作，改善空间仍然有限。

### 用一个例子理解

理解用例（非论文实验）：机器人要把插头插入插座，输入是当前画面和操作指令。原策略给出向前推的动作，修正模块提出先向左偏一点再推进。选择模块根据当前情况选出修正版交给机械臂执行。训练过程中，插入是否成功提供奖励，帮助辅助模块逐渐学会何时值得修改。

## 创新点或方法

SRS 保留原策略的生成能力，同时让辅助模块承担三种工作。引导让原策略更倾向于给出有用的动作，修正允许在这个动作的基础上产生原策略自身给不出的动作，选择则决定是否采用修正版。这样，修正模块可以尝试更大胆的变化，而原动作仍然是可选项。训练时冻结基础策略，利用在线交互得到的任务奖励学习辅助能力。执行时生成原动作及其修正版，再选出要执行的动作。摘要未说明各模块的网络结构、奖励分配或选择依据。

### 方法如何工作

1. 冻结预训练策略，保留从示范中学到的操作能力，让辅助模块通过任务交互学习改进动作。
2. 引导基础策略提出一个更适合当前任务的候选动作，利用已有技能缩小搜索范围。
3. 以原动作为起点生成修正版，使系统有机会尝试原策略难以产生的动作。
4. 比较两个候选并执行其中一个，避免每次都必须接受修改。训练期间再用任务奖励改进辅助模块。

### 必要术语

- 生成式策略：根据当前观察生成可能的机器人动作；这里负责提供原始候选。
- 在线强化学习：在持续执行任务的过程中利用奖励更新决策能力；SRS 用它训练辅助模块。
- 动作分布：策略在给定情境下可能生成哪些动作，以及各自出现的可能性；修正模块试图突破原有分布的限制。

## 证据

摘要称，在标准仿真基准和真实机器人操作任务中，SRS 均优于此前用于改进预训练策略的强化学习方法。两类环境的结果支持这套做法具有实际适用性。不过，摘要没有列出任务名称、具体基线、成功率、交互次数或计算成本，无法据此判断提高幅度，也无法判断同等训练预算下的优势。

## 局限

保留原动作并不自动保证执行更可靠，选择模块也可能挑错。我最想核查的是修正动作真正挽救了多少次失败，又有多少次把原本能成功的动作改坏了，以及选择模块能否识别这两种情况。

- **判断**：值得读到模块消融和在线训练细节，关键是弄清突破原策略动作范围后，选择机制能否稳定兑现这部分收益。

## 研究关联

当一个已有策略大部分时间表现不错，只在少数关键动作上失败时，值得分别检查两个问题：它有没有能力产生成功动作，以及系统能不能认出哪个动作更好。这两个瓶颈需要不同的训练目标，SRS 给出了把它们分开处理的具体设计。

### 下一步读哪里

先核查引导和修正分别作用于生成过程的哪个位置，再看选择模块如何学习比较两个候选动作。实验部分优先找只有引导、加入修正、再加入选择的逐项对比，并检查各组是否使用相同的环境交互预算。

- **概念**：世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：30
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/Steer, Refine, and Select Adapting Generative Policies for Robot Manipulation vi.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Pretrained robot policies typically acquire their competence from demonstrations, so adapting such policies to specific tasks by supervised fine-tuning remains bounded in performance by demonstration data, which is expensive to collect. Reinforcement learning (RL) from task rewards removes such dependence on demonstrations, but training robot policies with RL is computationally expensive and unstable, particularly for those based on generative models. Recent approaches circumvent this difficulty by keeping a given policy frozen and training a separate module with RL. However, the current methods are restricted to the distribution the base policy has learned, yielding limited performance improvement. In this paper, we propose Steer, Refine, and Select (SRS), a new online RL framework for robot policies, which leaves the base policy intact and improves it with supporting modules. SRS adopts not only steering, as in previous methods, but also refinement and selection to further enhance performance, where refinement generates an action beyond those that the base policy can produce, and selection chooses the more suitable action from two candidate actions: the action the base policy proposes and a refined action built from it. We demonstrate that SRS consistently outperforms prior RL methods for improving a pretrained policy across standard simulation benchmarks and real-world manipulation tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28005v1
- Authors: Yongjae Shin, Seongmin Kim, Jongseong Chae, Jongeui Park, Jeongwoo Park, Youngchul Sung
- Published: 2026-12-17T06:21:57Z
- Age days: 2

</details>
