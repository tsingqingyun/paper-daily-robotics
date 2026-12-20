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
url: "https://arxiv.org/abs/2612.28667v1"
published: "2026-12-17T13:33:01Z"
age_days: 2
score: 39
created: 2026-12-20
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习"]
---

# SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> SOFT-VLA 让气动软机械臂通过相机观察自己弯成什么样，再结合上一次发出的气压指令，决定接下来怎样充放气。它在仿真中完成了轨迹跟踪和按语言指令搬运物体。

## 问题

软机械臂整段都能弯曲，气压与变形的关系复杂，也没有方便安装编码器的刚性关节。只在末端贴标记能够测到一个点，却看不到其余部分怎样弯曲、周围有什么物体。控制器还要在学习抓新物体时保留旧技能。[S2](https://arxiv.org/html/2612.28667v1#S1.p1.1) [S3](https://arxiv.org/html/2612.28667v1#S1.F1) [S4](https://arxiv.org/html/2612.28667v1#S1.p2.1) [S5](https://arxiv.org/html/2612.28667v1#S1.p3.1) [S6](https://arxiv.org/html/2612.28667v1#S1.p4.1)

### 用一个例子理解

理解用例（非论文实验）：给软臂一组沿波浪线移动的目标画面。控制器发现当前末端落在目标左侧，结合刚才的充气指令生成下一段压力调整，执行一部分后重新拍照，再修正偏差。

## 创新点或方法

作者把相机画面和最近发出的压力指令一起输入小型网络。相似的外形可能出现在不同运动阶段，上一条指令能补充动作背景。跟踪任务输入未来目标图像，抓放任务输入近期画面和语言指令。训练时模仿仿真专家，依次学习新物体时混入旧示范。运行时预测未来 10 步压力变化，只执行前 5 步再重新观察 [S17](https://arxiv.org/html/2612.28667v1#S3.SS2.p1.1) [S18](https://arxiv.org/html/2612.28667v1#S3.SS2.p2.1) [S19](https://arxiv.org/html/2612.28667v1#S3.I1.i2) [S20](https://arxiv.org/html/2612.28667v1#S3.SS2.p4.1) [S21](https://arxiv.org/html/2612.28667v1#S3.SS2.p5.1) [S22](https://arxiv.org/html/2612.28667v1#S3.SS2.p7.1) [S23](https://arxiv.org/html/2612.28667v1#S3.SS2.p8.1) [S24](https://arxiv.org/html/2612.28667v1#S3.SS2.p9.1)。

### 方法如何工作

1. 跟踪时观察当前软臂和未来目标图，抓放时观察当前与历史画面并读取指令，确定要完成的运动。
2. 把视觉信息与最近发出的压力指令合并，为当前形状补充产生它的控制信息。
3. 预测一串压力增减量，累加到已有指令上，并限制压力大小和变化速度。
4. 执行前半段后重新获取画面，用最新指令和实际可见的形变更新后续动作。

### 必要术语

- 本体感觉：机器人对自身姿态等内部状态的直接测量；本文控制器不读取关节状态或真实末端位置。
- 滚动时域控制：每次规划一段，只执行其中一部分就重新规划；给视觉纠偏留出机会。
- 示范回放：学习新任务时穿插旧任务样本；减少模型忘记先前抓取技能的风险。

## 证据

MuJoCo 中使用双模块 AM I-Support 软臂，三种策略使用相同示范和数据划分 [S28](https://arxiv.org/html/2612.28667v1#S4.p3.1)。在 6 种未见轨迹上，SOFT-VLA 的平均末端误差为 1.60±0.18 毫米，Diffusion Policy 为 2.80±0.28，RDT 为 6.46±1.03 毫米。连续学习 3 种物体后的抓放准确率分别为 83.3%、67.7%、50.0%。SOFT-VLA 两项任务每次训练分别耗时 12 和 23 分钟 [S31](https://arxiv.org/html/2612.28667v1#S4.SS1.p3.1) [S32](https://arxiv.org/html/2612.28667v1#S4.T1) [S33](https://arxiv.org/html/2612.28667v1#S4.T1.2)。这些结果支持它在该仿真设置下兼顾精度和训练效率。

## 局限

作者明确限定为单一仿真机器人和三种物体 [S36](https://arxiv.org/html/2612.28667v1#S6.p2.1)。跟踪目标图来自专家预录轨迹 [S31](https://arxiv.org/html/2612.28667v1#S4.SS1.p3.1)，因此结果体现的是跟随视觉参考的能力。真实气路延迟、漏气或负载变化导致指令与实际压力不一致时，视觉能否及时纠偏仍待验证。

- **判断**：值得读控制循环和实验协议，尤其要看清毫米级精度依赖怎样的目标输入，再判断能否迁移到真机。

## 研究关联

当内部状态难以测量时，可以先检查控制系统已经保存了哪些信息。把上一条执行指令与当前画面配对，可能帮助模型区分外形相似、运动趋势不同的状态，而且不需要额外安装传感器。

### 下一步读哪里

先看 [S20](https://arxiv.org/html/2612.28667v1#S3.SS2.p4.1) [S21](https://arxiv.org/html/2612.28667v1#S3.SS2.p5.1) [S22](https://arxiv.org/html/2612.28667v1#S3.SS2.p7.1) [S23](https://arxiv.org/html/2612.28667v1#S3.SS2.p8.1) 对比两项任务的图像输入，再读 [S29](https://arxiv.org/html/2612.28667v1#S4.SS1.p1.1) [S30](https://arxiv.org/html/2612.28667v1#S4.SS1.p2.1) [S31](https://arxiv.org/html/2612.28667v1#S4.SS1.p3.1) 了解专家如何生成参考轨迹。建议核查 [S35](https://arxiv.org/html/2612.28667v1#S5.T2) 所指的消融结果，分别去掉上一条压力指令和旧示范回放会损失多少。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：39
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.28667v1
- 获取时间：2026-12-20T00:12:55.326727+00:00
- [S1] [SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation · 正文段落 1](https://arxiv.org/html/2612.28667v1#abstract1.1)
- [S2] [I INTRODUCTION · 正文段落 2](https://arxiv.org/html/2612.28667v1#S1.p1.1)
- [S3] [I INTRODUCTION · 正文段落 3](https://arxiv.org/html/2612.28667v1#S1.F1)
- [S4] [I INTRODUCTION · 正文段落 4](https://arxiv.org/html/2612.28667v1#S1.p2.1)
- [S5] [I INTRODUCTION · 正文段落 5](https://arxiv.org/html/2612.28667v1#S1.p3.1)
- [S6] [I INTRODUCTION · 正文段落 6](https://arxiv.org/html/2612.28667v1#S1.p4.1)
- [S7] [I INTRODUCTION · 正文段落 7](https://arxiv.org/html/2612.28667v1#S1.p5.1)
- [S8] [I INTRODUCTION · 正文段落 8](https://arxiv.org/html/2612.28667v1#S1.I1.i1)
- [S9] [I INTRODUCTION · 正文段落 10](https://arxiv.org/html/2612.28667v1#S1.I1.i3)
- [S10] [II-A Vision-language-action models and Visuomotor Policies · 正文段落 11](https://arxiv.org/html/2612.28667v1#S2.SS1.p1.1)
- [S11] [II-B Learning-based control of soft continuum arms · 正文段落 12](https://arxiv.org/html/2612.28667v1#S2.SS2.p1.1)
- [S12] [II-C Vision-language control of soft robots · 正文段落 13](https://arxiv.org/html/2612.28667v1#S2.SS3.p1.1)
- [S13] [III-A Simulation and Modeling · 正文段落 15](https://arxiv.org/html/2612.28667v1#S3.SS1.p1.1)
- [S14] [III-A Simulation and Modeling · 正文段落 16](https://arxiv.org/html/2612.28667v1#S3.E1)
- [S15] [III-A Simulation and Modeling · 正文段落 17](https://arxiv.org/html/2612.28667v1#S3.SS1.p1.2)
- [S16] [III-A Simulation and Modeling · 正文段落 18](https://arxiv.org/html/2612.28667v1#S3.E2)
- [S17] [III-B VLA Control · 正文段落 24](https://arxiv.org/html/2612.28667v1#S3.SS2.p1.1)
- [S18] [III-B VLA Control · 正文段落 25](https://arxiv.org/html/2612.28667v1#S3.SS2.p2.1)
- [S19] [III-B VLA Control · 正文段落 27](https://arxiv.org/html/2612.28667v1#S3.I1.i2)
- [S20] [III-B VLA Control · 正文段落 28](https://arxiv.org/html/2612.28667v1#S3.SS2.p4.1)
- [S21] [III-B VLA Control · 正文段落 29](https://arxiv.org/html/2612.28667v1#S3.SS2.p5.1)
- [S22] [III-B VLA Control · 正文段落 31](https://arxiv.org/html/2612.28667v1#S3.SS2.p7.1)
- [S23] [III-B VLA Control · 正文段落 32](https://arxiv.org/html/2612.28667v1#S3.SS2.p8.1)
- [S24] [III-B VLA Control · 正文段落 33](https://arxiv.org/html/2612.28667v1#S3.SS2.p9.1)
- [S25] [IV Experiments & Evaluation · 正文段落 37](https://arxiv.org/html/2612.28667v1#S4.p1.1)
- [S26] [IV Experiments & Evaluation · 正文段落 38](https://arxiv.org/html/2612.28667v1#S4.I1.i1)
- [S27] [IV Experiments & Evaluation · 正文段落 39](https://arxiv.org/html/2612.28667v1#S4.I1.i2)
- [S28] [IV Experiments & Evaluation · 正文段落 40](https://arxiv.org/html/2612.28667v1#S4.p3.1)
- [S29] [IV-A Trajectory Tracking Experiment · 正文段落 41](https://arxiv.org/html/2612.28667v1#S4.SS1.p1.1)
- [S30] [IV-A Trajectory Tracking Experiment · 正文段落 42](https://arxiv.org/html/2612.28667v1#S4.SS1.p2.1)
- [S31] [IV-A Trajectory Tracking Experiment · 正文段落 43](https://arxiv.org/html/2612.28667v1#S4.SS1.p3.1)
- [S32] [IV-A Trajectory Tracking Experiment · 正文段落 44](https://arxiv.org/html/2612.28667v1#S4.T1)
- [S33] [IV-A Trajectory Tracking Experiment · 正文段落 45](https://arxiv.org/html/2612.28667v1#S4.T1.2)
- [S34] [IV-A Trajectory Tracking Experiment · 正文段落 46](https://arxiv.org/html/2612.28667v1#S4.F4)
- [S35] [V Ablation Study · 正文段落 60](https://arxiv.org/html/2612.28667v1#S5.T2)
- [S36] [VI Conclusion & Discussion · 正文段落 64](https://arxiv.org/html/2612.28667v1#S6.p2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/SOFT-VLA Vision-Language-Action Policy for Proprioception-free Soft Robot Contro.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vations, task-specific goals, and previous pressure commands. The framework requires no proprioceptive feedback, physical markers, embedded sensors, or explicit robot model. We train and evaluate SOFT-VLA in MuJoCo using a two-module AM I- Support soft robotic arm with a gripper on two tasks: (i) visual trajectory tracking conditioned on future goal images, and (ii) continual pick-and-place conditioned on natural-language instructions. SOFT-VLA tracks six held-out shapes with a mean error of 1.60 mm and achieves 83.3% accuracy across the three-object pick-and-place task, retaining previously learned skills through demonstration replay. Across both tasks, SOFT- VLA outperforms Diffusion Policy and Robotics Diffusion Transformer, achieving lower tracking error and higher pick- and-place success with substantially less training time.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28667v1
- Authors: Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale, Egidio Falotico, Fares Abu Dakka
- Published: 2026-12-17T13:33:01Z
- Age days: 2

</details>
