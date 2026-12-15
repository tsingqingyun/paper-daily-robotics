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
url: "https://arxiv.org/abs/2612.18506v1"
published: "2026-12-11T13:37:28Z"
age_days: 3
score: 30
created: 2026-12-15
concepts: ["机器人学习", "具身智能评测与基准"]
---

# Neural Motion Generator: Learning Ordered Multi-Goal Motion without Demonstrations

> [!summary] 这篇论文到底做了什么（基于摘要）
> NMG 让机械臂自己学会按顺序到达多个目标，无需专家演示。巧处在于先让关节在允许范围内随机走出一条路，用它生成可达目标，然后丢掉这条路，让策略自己学怎么走。

## 问题

多阶段操作要求机械臂依次到达多个位置，还要把末端姿态调准。前一步稍有偏差，就可能影响后面的动作。已有神经运动规划器通常需要离线求解器生成大量示范轨迹，普通无模型强化学习则需要大量试错，在连续多个阶段都要求高精度时尤其难学。这里既要便宜地生成可解的训练题，也要让策略学会精确纠偏。

### 用一个例子理解

理解用例（非论文实验）：给机械臂依次指定靠近料盒、下降、闭合夹爪和抬起的目标。策略根据实际关节状态追踪当前目标，达到要求后切换到下一个。若抬起途中关节被碰偏，下一步就根据偏离后的状态重新输出动作。

## 创新点或方法

NMG 从机器人运动学模型出发，在关节范围内随机生成运动，用正向运动学算出对应的末端位姿，保留有序目标并丢弃生成路径。训练时，策略根据当前状态和正在追踪的目标持续输出动作，再沿整段闭环执行过程计算解析梯度，让后续误差也能影响前面动作的学习。每种机器人从头训练一个策略。推理时逐步跟踪当前目标，单步计算量不随目标序列变长而增加。

### 方法如何工作

1. 让关节在允许范围内随机运动，先得到一条运动学上可行的路径。
2. 计算路径对应的末端位姿，提取有序目标后丢掉路径，得到有解但没有动作标签的训练任务。
3. 让策略根据当前状态追踪正在执行的目标，连续运行后得到整段运动及其误差。
4. 沿整段运动计算误差对策略参数的影响，更新策略，使早期动作也能从后续到达情况中学习。
5. 部署时根据最新状态逐步输出动作，完成当前目标后继续下一个，使长序列也能维持固定的单步计算量。

### 必要术语

- 正向运动学：根据各关节的位置计算机械臂末端的位置和朝向；用来从可行运动生成目标。
- 解析策略梯度（APG）：沿可求导的运动过程计算策略参数怎样影响最终误差；让整段执行结果直接指导训练。
- 闭环控制：每一步都根据机器人最新状态决定动作；使策略有机会在受到扰动后纠正偏差。

## 证据

摘要报告，在 NMG-Bench 的六、七自由度机械臂上，面对未见过的请求，NMG 自由空间到达率超过 98%，每个控制步耗时 0.30 毫秒。相同训练预算下，PPO 在严格多目标容差任务中的成功率低于 1%。七自由度抓放任务上，NMG 与轨迹优化、微分逆运动学相当，在六自由度机械臂上优于两者。作者还报告了更长序列和关节受扰后的恢复表现。

## 局限

运动学上可达，并不保证有障碍物、接触或负载时也能完成。摘要没有明确哪些结果来自真机，也未说明自由空间到达率按单个目标还是整段序列统计，因此不能将 98% 直接当作真机完整抓放成功率。

- **判断**：值得精读训练任务生成和整段梯度计算，尤其适合想弄清无示范学习为什么能达到严格运动精度的读者。

## 研究关联

当随机指定目标很容易产生无解任务，而生成一段合法运动却很容易时，可以反过来从运动生成训练题。原路径只用来证明有解，策略不必继承随机路径里多余的绕行。

### 下一步读哪里

先看目标切换条件和整段误差如何计算，再核查长序列训练的内存开销、计时硬件，以及 PPO 是否使用相同的目标生成方式。实验部分优先确认整段成功率与单目标到达率的区别。

- **概念**：机器人学习 具身智能评测与基准
- **筛选分数**：30
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Neural Motion Generator Learning Ordered Multi-Goal Motion without Demonstration.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Developing robotic controllers for multi-stage manipulation requires both efficient learning and precise, reactive motion execution. Existing neural motion planners rely on imitating costly trajectory datasets from offline solvers, while model-free reinforcement learning methods are sample-intensive and struggle to meet tight position and orientation tolerances across sequential stages. To address these limitations, we propose Neural Motion Generator (NMG), which trains one closed-loop policy per robot from scratch using only the robot's kinematic model to reach ordered sequences of joint-space and gripper goals without demonstrations. To construct feasible training tasks without an external planner, NMG reverses task generation by mapping bounded joint-space random walks through forward kinematics and discarding the paths, ensuring that every goal sequence is solvable with zero action labels. NMG then optimizes an active-goal Transformer via full-horizon pathwise analytic policy gradients (APG) across closed-loop rollouts, keeping per-step compute constant regardless of sequence length and satisfying strict multi-goal tolerances where PPO achieves less than 1% success under the same training budget. Evaluated zero-shot on unseen requests in our multi-arm benchmark (NMG-Bench) across 6- and 7-DoF arms, NMG exceeds 98% free-space arrival at 0.30 ms per control step, runs several times faster per query than GPU trajectory optimization, generalizes to longer unseen sequences, and recovers online from large joint disturbances. On multi-stage manipulation tasks, NMG matches trajectory optimization and differential inverse kinematics on 7-DoF pick-and-place and outperforms both on the non-redundant 6-DoF arm.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18506v1
- Authors: Chen Yang, Yueci Deng, Zhiyuan Hong, Xudong Han, Jian Chen, Jietao Chen, Kui Jia, Guiliang Liu
- Published: 2026-12-11T13:37:28Z
- Age days: 3

</details>
