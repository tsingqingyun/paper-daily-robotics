---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: body-excerpts
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.05666v1"
published: "2026-12-03T13:19:14Z"
age_days: 2
score: 45
created: 2026-12-06
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Thor2 让人形机器人在手上受力时还能跟上参考动作、稳住全身。它用同步录制的人体动作和双手受力教机器人何时该补偿，部署时从观测历史估计负载相关状态。

## 问题

推车时，伸手、碰到车和真正发力可能只隔几帧，但手臂、躯干和腿需要做不同补偿。普通动作示范只记录姿势，相似的前倾动作可能在推、拉，也可能还没接触。仿真里随意加力能训练抗扰，但力出现的时刻和方向若与动作无关，策略可能在空载时也改变姿态，从而追不准参考 [S2](https://arxiv.org/html/2612.05666v1#S1.p1.1) [S3](https://arxiv.org/html/2612.05666v1#S1.p2.1)[S10](https://arxiv.org/html/2612.05666v1#S2.SS1.p2.1)。

### 用一个例子理解

理解用例（非论文实验）。控制器收到向前推一辆手推车的参考动作。车轮受阻后，机器人从近期关节状态、动作记录和跟踪误差推断负载发生变化，再输出调整后的腿、躯干和手臂关节目标，使身体在继续推的同时维持支撑。

## 创新点或方法

Thor2 先录下同一时刻的全身姿势和双手三维力，把力缩放到人形平台的驱动与支撑能力允许的范围，再混入加随机手部扰动的开源动作。控制器先学空载跟踪，再用幅度受限的特征修正支路适应负载。估计器从近期本体感知、参考动作和动作记录预测教师用仿真真值得到的内部表示。之后固定估计器，微调学生控制器，让它习惯用估计结果闭环执行。部署时学生输出关节位置目标，手部无需力传感器 [S5](https://arxiv.org/html/2612.05666v1#S1.F2) [S6](https://arxiv.org/html/2612.05666v1#S1.p3.1) [S7](https://arxiv.org/html/2612.05666v1#S1.I1.i1)[S17](https://arxiv.org/html/2612.05666v1#S3.SS3.SSS1.p1.1) [S18](https://arxiv.org/html/2612.05666v1#S3.SS3.SSS4.p1.1)。

### 方法如何工作

1. 同步记录人体姿势和手部受力，让每段动作保留何时接触、朝哪施力的信息。
2. 把记录的力调整到机器人可承受的范围，再混入带随机扰动的动作，覆盖对齐负载和一般扰动。
3. 先建立空载跟踪能力，再训练受限的特征修正，使策略能在有负载时调整全身动作。
4. 让学生从可用观测历史估计负载相关表示，以估计值微调控制器，最终在硬件上输出关节目标。

### 必要术语

- 动作与力的相位对齐：同一动作阶段对应当时发生的力；在本文中用于学习接触时机和全身补偿。
- 有界特征残差：给控制器内部表示加一个幅度受限的修正；在本文中用于适应负载并尽量保留空载跟踪。
- 状态估计器：从连续观测推断当前难以直接测量的状态；在本文中输出供学生使用的负载相关内部表示。

## 证据

Unitree G1 混合负载仿真中，Thor2 的跟踪成功率为 85.33%，最强基线 HEFT 为 78.14%；此指标同时要求不跌倒且跟踪误差不过度持续 [S20](https://arxiv.org/html/2612.05666v1#S3.T2.5.1)[S22](https://arxiv.org/html/2612.05666v1#S4.p2.1)[S28](https://arxiv.org/html/2612.05666v1#S4.SS3.p1.1)。在另一组回放实录力的仿真消融里，完整模型为 89.82%，保留力分布但打乱动作与力的配对后为 82.34% [S16](https://arxiv.org/html/2612.05666v1#S3.T1.5.1)[S24](https://arxiv.org/html/2612.05666v1#S4.SS1.p1.1) [S25](https://arxiv.org/html/2612.05666v1#S4.SS1.p2.1)。真机零样本展示包括 VR 遥操作拉车、提水袋和开门 [S4](https://arxiv.org/html/2612.05666v1#S1.F1)[S6](https://arxiv.org/html/2612.05666v1#S1.p3.1)；VLA 自主推拉车最高提升 50 个百分点的结果来自仿真，所给节选未列逐条件基线分数 [S1](https://arxiv.org/html/2612.05666v1#abstract1.1)。

## 局限

作者把验证范围限定在单一平台上的双手末端接触 [S29](https://arxiv.org/html/2612.05666v1#S5.p1.1)。配对消融支持动作与力的对应在该仿真设置中确实有贡献。我会再核查真机在不同负载下的重复试验、失稳率和跟踪误差，判断遥操作展示能支持多强的稳定性结论。

- **判断**：值得细读错配力与去掉残差支路的两组消融，它们分别检验了同步数据和控制器改动的作用。

## 研究关联

如果数据里的外力与任务阶段紧密相关，可以先做一个简单的对照：保留同一批力，只打乱它们与动作的配对。这样能看出模型需要学的是抵抗多大扰动，还是在特定姿势和时机做补偿。

### 下一步读哪里

把三种加力条件下的对照放在一起看 [S15](https://arxiv.org/html/2612.05666v1#S3.T1) [S16](https://arxiv.org/html/2612.05666v1#S3.T1.5.1)[S24](https://arxiv.org/html/2612.05666v1#S4.SS1.p1.1) [S25](https://arxiv.org/html/2612.05666v1#S4.SS1.p2.1) [S26](https://arxiv.org/html/2612.05666v1#S4.SS1.p3.1) [S27](https://arxiv.org/html/2612.05666v1#S4.SS1.p4.1)，再用 [S17](https://arxiv.org/html/2612.05666v1#S3.SS3.SSS1.p1.1) [S18](https://arxiv.org/html/2612.05666v1#S3.SS3.SSS4.p1.1) 核对估计器的观测和学生微调顺序。若要复用，下一步查动作与力如何同步、力如何缩放，以及残差幅度怎样约束。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：45
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.05666v1
- 获取时间：2026-12-06T00:10:10.335419+00:00
- [S1] [Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion–Force Priors Thanks: †Corresponding author. · 正文段落 1](https://arxiv.org/html/2612.05666v1#abstract1.1)
- [S2] [I Introduction · 正文段落 2](https://arxiv.org/html/2612.05666v1#S1.p1.1)
- [S3] [I Introduction · 正文段落 3](https://arxiv.org/html/2612.05666v1#S1.p2.1)
- [S4] [I Introduction · 正文段落 4](https://arxiv.org/html/2612.05666v1#S1.F1)
- [S5] [I Introduction · 正文段落 5](https://arxiv.org/html/2612.05666v1#S1.F2)
- [S6] [I Introduction · 正文段落 6](https://arxiv.org/html/2612.05666v1#S1.p3.1)
- [S7] [I Introduction · 正文段落 8](https://arxiv.org/html/2612.05666v1#S1.I1.i1)
- [S8] [I Introduction · 正文段落 10](https://arxiv.org/html/2612.05666v1#S1.I1.i3)
- [S9] [II-A Humanoid Whole-Body Tracking and Force-Aware Control · 正文段落 11](https://arxiv.org/html/2612.05666v1#S2.SS1.p1.1)
- [S10] [II-A Humanoid Whole-Body Tracking and Force-Aware Control · 正文段落 12](https://arxiv.org/html/2612.05666v1#S2.SS1.p2.1)
- [S11] [II-B Human Demonstration Data for Physical Interaction · 正文段落 13](https://arxiv.org/html/2612.05666v1#S2.SS2.p1.1)
- [S12] [III Method · 正文段落 14](https://arxiv.org/html/2612.05666v1#S3.p1.1)
- [S13] [III-A Portable Synchronized Motion–Force Acquisition · 正文段落 15](https://arxiv.org/html/2612.05666v1#S3.SS1.p1.1)
- [S14] [III-A Portable Synchronized Motion–Force Acquisition · 正文段落 18](https://arxiv.org/html/2612.05666v1#S3.SS1.p2.2)
- [S15] [III-A Portable Synchronized Motion–Force Acquisition · 正文段落 20](https://arxiv.org/html/2612.05666v1#S3.T1)
- [S16] [III-A Portable Synchronized Motion–Force Acquisition · 正文段落 21](https://arxiv.org/html/2612.05666v1#S3.T1.5.1)
- [S17] [III-C1 Base Policy Training · 正文段落 29](https://arxiv.org/html/2612.05666v1#S3.SS3.SSS1.p1.1)
- [S18] [III-C4 Policy Fine-Tuning · 正文段落 36](https://arxiv.org/html/2612.05666v1#S3.SS3.SSS4.p1.1)
- [S19] [III-C4 Policy Fine-Tuning · 正文段落 37](https://arxiv.org/html/2612.05666v1#S3.T2)
- [S20] [III-C4 Policy Fine-Tuning · 正文段落 38](https://arxiv.org/html/2612.05666v1#S3.T2.5.1)
- [S21] [IV Experiments · 正文段落 39](https://arxiv.org/html/2612.05666v1#S4.p1.1)
- [S22] [IV Experiments · 正文段落 40](https://arxiv.org/html/2612.05666v1#S4.p2.1)
- [S23] [IV Experiments · 正文段落 41](https://arxiv.org/html/2612.05666v1#S4.F4)
- [S24] [IV-A Ablation Studies under Varying Hand Loads · 正文段落 42](https://arxiv.org/html/2612.05666v1#S4.SS1.p1.1)
- [S25] [IV-A Ablation Studies under Varying Hand Loads · 正文段落 43](https://arxiv.org/html/2612.05666v1#S4.SS1.p2.1)
- [S26] [IV-A Ablation Studies under Varying Hand Loads · 正文段落 44](https://arxiv.org/html/2612.05666v1#S4.SS1.p3.1)
- [S27] [IV-A Ablation Studies under Varying Hand Loads · 正文段落 45](https://arxiv.org/html/2612.05666v1#S4.SS1.p4.1)
- [S28] [IV-C Comparison with Baseline Controllers · 正文段落 50](https://arxiv.org/html/2612.05666v1#S4.SS3.p1.1)
- [S29] [V Conclusion · 正文段落 59](https://arxiv.org/html/2612.05666v1#S5.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Thor2 Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity. We present Thor2, a force-aware whole-body control framework learned from synchronized motion-force demonstrations. Our portable acquisition system integrates VR motion capture with bimanual 3-axis force sensing to record spatiotemporally aligned whole-body poses and hand forces, which undergo dynamics-feasible scaling and are mixed with large-scale open-source motions under random hand perturbations. Through a four-stage progressive training paradigm, Thor2 introduces a bounded feature-space residual branch to mitigate representational interference during load adaptation, paired with a state estimator that implicitly infers force-aware latents from observation history without hand force sensors at deployment. On the Unitree G1, Thor2 preserves unloaded tracking fidelity while raising simulated loaded tracking success to 85.3% (7.2 percentage points above the strongest baseline), and transfers zero-shot from simulation to the real robot for diverse forceful tasks. Beneath high-level vision-language-action (VLA) policies, Thor2 further boosts closed-loop autonomous manipulation success in simulated dynamic cart pushing and pulling by up to 50 percentage points.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05666v1
- Authors: Gangyang Li, Weitao Zhang, Hongwu Wang, Hongzhe Shi, Chenhao Yu, Zhongyuan Wang, Shaqi Luo
- Published: 2026-12-03T13:19:14Z
- Age days: 2

</details>
