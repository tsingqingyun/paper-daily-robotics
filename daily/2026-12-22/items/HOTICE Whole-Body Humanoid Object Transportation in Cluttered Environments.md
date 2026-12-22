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
url: "https://arxiv.org/abs/2609.25363"
published: "Mon, 21 Dec 2026 00:00:00 -0500"
age_days: 0
score: 38
created: 2026-12-22
concepts: ["智能体 Agent", "世界模型", "机器人学习", "Sim2Real"]
---

# HOTICE: Whole-Body Humanoid Object Transportation in Cluttered Environments

> [!summary] 这篇论文到底做了什么（基于摘要）
> 人形机器人抱着东西穿过杂物时，身体能过去，手里的东西却可能撞上障碍。HOTICE 分别计算身体和物体该往哪里避让，再让负责上身和下身的两个控制策略一起学会搬运。

## 问题

搬运时，机器人和物体都占据空间，而且两者的位置可以相对变化。侧身能让肩膀通过，却可能把箱角转向墙壁。摘要指出，现有方法在身体和载荷同时受限时表现吃力，而让一个策略直接探索全身关节如何配合，动作选择又太多。

### 用一个例子理解

理解用例（非论文实验）：机器人横抱长盒穿过两排椅子。身体前方还有空隙，盒子右端却接近椅背。控制策略根据两处不同的避障提示，让下身向左错步、上身调整盒子朝向，输出一组协调的搬运动作。

## 创新点或方法

HOTICE 把避障和控制分别拆开。避障时保留身体与物体各自受到的空间约束，让策略有机会分辨该挪脚还是调整手中物体。控制时让两个智能体分别负责上下身，共享状态和奖励，使局部动作服从同一个搬运目标。训练阶段还让能获得额外信息的教师策略分别学习，再把经验蒸馏给一个学生策略。部署时使用学生策略，教师掌握哪些额外信息、学生如何感知障碍，摘要未说明。

### 方法如何工作

1. 分别考虑机器人与载荷周围的障碍，得到两组避让提示，避免遗漏伸出身体轮廓的部分。
2. 把全身控制分给上下身两个智能体，缩小各自需要探索的动作范围。
3. 让双方观察共享状态并接受共同奖励，使走路和调整物体姿态能够互相配合。
4. 将多个教师的行为蒸馏到一个学生策略中，让部署时的同一套策略应对不同场景。

### 必要术语

- 势场：用空间位置表达靠近障碍时该往哪里避让；本文分别为身体和载荷提供引导。
- 特权信息：训练时教师能够使用、部署时未必可得的信息；本文借它帮助教师学习搬运。
- 策略蒸馏：让学生学习教师的行为；本文用它把多个专门策略合并为一个部署策略。

## 证据

作者在 MuJoCo 仿真和真实 Unitree G1 上测试了杂乱环境中的搬运，涉及不同形状的物体，并报告能适应未见过的杂乱场景（摘要）。这支持方法具备真机运行的可行性。摘要没有给出基线、成功率、碰撞率、测试次数，也没有分别列出仿真与真机的未见场景表现，因而无法判断优势有多大。

## 局限

我最想核查的是，物体形状变化时系统需要哪些先验几何信息。若部署前必须准确知道载荷轮廓，迁移到临时拿起的陌生物体就多了一项条件。摘要没有交代这一点。

- **判断**：值得细读避障信号和上下身协作的设计，至于哪项改动贡献最大，要看拆分实验再判断。

## 研究关联

当机器人携带的物体明显改变了通行范围，可以先检查避障信号是否能区分身体和载荷。即使两者最终都要安全通过，区分风险来自哪里，也能给控制策略更多调整姿态的依据。

### 下一步读哪里

先看身体与物体各用哪些几何位置计算势场，再查共享奖励怎样处理避障、平衡和搬运进度之间的冲突。最后找真机分项结果，确认哪些变化在训练中从未出现。

- **概念**：智能体 Agent 世界模型 机器人学习 Sim2Real
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-22/HOTICE Whole-Body Humanoid Object Transportation in Cluttered Environments.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2609.25363v2 Announce Type: replace Abstract: Object transportation is a fundamental capability for humanoid robots operating in real-world, human-centric environments, yet existing methods struggle when clutter constrains free space around both the robot and its carried payload. We present HOTICE, a whole-body humanoid learning framework for transporting objects through such cluttered environments. First, we introduce Humanoid-Object Decoupled Potential Fields, which jointly encode collision-avoidance guidance for the robot and the carried object, enabling coordinated, obstacle-aware motion for both. Second, to address the large action space inherent to whole-body loco-manipulation, we design a dual-agent reinforcement learning architecture that decouples upper- and lower-body control while preserving whole-body coordination via shared state observations and rewards. To train a policy that generalizes across diverse cluttered scenes, we further employ a specialist-to-generalist distillation strategy, in which privileged teacher policies are distilled into a single deployable student policy. We evaluate HOTICE in MuJoCo simulation and on a real Unitree G1 humanoid, demonstrating effective and robust object transportation across cluttered scenarios for objects of varying shapes. Our results show that HOTICE reliably coordinates whole-body motion and object-aware collision avoidance, generalizing effectively to previously unseen cluttered environments while achieving strong performance in sim2real deployment.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2609.25363
- Authors: Toan Nguyen, Weiduo Yuan, Siheng Zhao, Yue Wang, Daniel Seita
- Published: Mon, 21 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
