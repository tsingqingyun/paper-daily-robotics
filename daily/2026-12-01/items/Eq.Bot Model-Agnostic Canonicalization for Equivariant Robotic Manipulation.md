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
url: "https://arxiv.org/abs/2611.40348v1"
published: "2026-11-30T03:36:02Z"
age_days: 1
score: 38
created: 2026-12-01
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Eq.Bot 先把观测转到策略熟悉的标准朝向，让原策略预测一次，再把抓取位置和手腕姿态转回现场坐标。物体转了一个角度时，它希望动作也跟着转同样的角度。

## 问题

策略能认出目标，仍可能在目标转向后伸错方向。用增强数据覆盖各种朝向需要更多训练，专门的等变网络要改策略内部，帧平均则往往要多次调用策略。还有一个接口问题：抓取像素、末端位姿和双臂关节角的变换规则各不相同。[S2](https://arxiv.org/html/2611.40348v1#S1.p1.1)[S4](https://arxiv.org/html/2611.40348v1#S1.p2.1)[S11](https://arxiv.org/html/2611.40348v1#S2.SS3.p1.1)

### 用一个例子理解

理解用例（非论文实验）：输入是顶视图和“把带把手的零件放进匹配卡槽”，零件和卡槽相对常见布局一起转了 90 度。系统把图像转回标准朝向，策略在该坐标下给出抓点、放点和夹爪方向，再把它们转回台面坐标，输出机械臂实际该到的位置和朝向。

## 创新点或方法

Eq.Bot 把坐标处理放在策略前后。DirNet 用会随输入旋转而有规律变化的特征给候选朝向打分，OptNet 则比较旋转后图像的特征与可学习参照。训练时用选出的变换同时对齐观测和示范动作，在保留原架构与训练方案的前提下，联合更新朝向估计器和原策略中可训练的部分。推理用对齐后的观测调用一次策略，再按输出类型恢复动作。像素位置直接旋转，绝对位姿做刚体变换，关节目标通过正、逆运动学换算。[S16](https://arxiv.org/html/2611.40348v1#S4.F2)[S22](https://arxiv.org/html/2611.40348v1#S5.SS1.p3.1)[S23](https://arxiv.org/html/2611.40348v1#S5.SS1.p4.1)[S28](https://arxiv.org/html/2611.40348v1#Sx3.p1.1)[S29](https://arxiv.org/html/2611.40348v1#Sx3.T5.5)

### 方法如何工作

1. 从当前观测估计对齐变换，让互为支持范围内旋转的场景尽量进入同一朝向。[S15](https://arxiv.org/html/2611.40348v1#S4.p1.1)[S16](https://arxiv.org/html/2611.40348v1#S4.F2)
2. 训练时同步变换示范动作标签，让策略看到的图像和要预测的动作处在同一坐标系。[S23](https://arxiv.org/html/2611.40348v1#S5.SS1.p4.1)[S28](https://arxiv.org/html/2611.40348v1#Sx3.p1.1)
3. 推理时只在对齐后的观测上调用基策略一次，得到标准坐标下的动作。[S16](https://arxiv.org/html/2611.40348v1#S4.F2)
4. 按原策略的动作表示把结果变回现场坐标，供机器人以原有接口执行。[S28](https://arxiv.org/html/2611.40348v1#Sx3.p1.1)[S29](https://arxiv.org/html/2611.40348v1#Sx3.T5.5)

### 必要术语

- 等变性：输入按指定规则旋转时，输出也按对应规则旋转；本文用它要求抓点和手腕方向跟着场景变化。
- 规范化坐标系：把不同朝向的观测变到同一参考朝向；基策略在这个坐标系里预测。
- 正／逆运动学：在关节角和手部位姿之间换算；本文借它恢复以关节目标表达的双臂动作。

## 证据

仿真比较覆盖 Ravens、LIBERO、VLABench 和 RoboTwin 2.0，分别对照对应的原策略。[S24](https://arxiv.org/html/2611.40348v1#S5.SS2.p1.1) 例如 Ravens 未见形状装箱在 100 条示范下，完成度得分为 CLIPORT 32.0%、OptNet 50.0%、DirNet 51.0%。[S17](https://arxiv.org/html/2611.40348v1#S5.T1)[S18](https://arxiv.org/html/2611.40348v1#S5.T1.7.1) 真机在 UR5e 上测试放物体、装箱和叠块，摘要报告有改善。所给节选缺少真机任务逐项成绩、测试次数和具体延迟，不能从 Ravens 的得分推算这些量。[S21](https://arxiv.org/html/2611.40348v1#S5.SS1.p2.1)[S22](https://arxiv.org/html/2611.40348v1#S5.SS1.p3.1)[S35](https://arxiv.org/html/2611.40348v1#Sx5.p3.1)

## 局限

作者指出，遮挡、对称物体和图像重采样会让标准朝向不稳，相邻时刻可能突然选到不同的参考系。[S34](https://arxiv.org/html/2611.40348v1#Sx5.p2.1) 主实验默认使用四个离散朝向，不能把成绩外推到任意三维视角。[S22](https://arxiv.org/html/2611.40348v1#S5.SS1.p3.1)[S26](https://arxiv.org/html/2611.40348v1#Sx2.p1.1) 我会核查闭环中的换帧是否引起动作跳变，以及双臂目标映回后是否仍可达。

- **判断**：值得细读动作恢复表和等变条件，因为能否复用这个方法取决于输出怎么换坐标，以及朝向估计能否保持一致。

## 研究关联

当任务规则对某类整体旋转保持一致，数据就可以先合到同一朝向来学。判断这招能不能接进现有策略，先核对动作究竟在哪个坐标系里表达，以及它是绝对目标还是相对增量。

### 下一步读哪里

逐项读 [S28](https://arxiv.org/html/2611.40348v1#Sx3.p1.1)–[S31](https://arxiv.org/html/2611.40348v1#Sx3.p4.3) 的像素、绝对位姿、增量和关节目标恢复规则。再按 [S34](https://arxiv.org/html/2611.40348v1#Sx5.p2.1)[S35](https://arxiv.org/html/2611.40348v1#Sx5.p3.1) 核查遮挡时的换帧频率、成对旋转输入的动作一致性误差，以及各策略的端到端延迟。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2611.40348v1
- 获取时间：2026-12-01T05:15:00.366999+00:00
- [S1] [Eq.Bot: Model-Agnostic Canonicalization for Equivariant Robotic Manipulation · 正文段落 1](https://arxiv.org/html/2611.40348v1#abstract1.1)
- [S2] [1 Introduction · 正文段落 2](https://arxiv.org/html/2611.40348v1#S1.p1.1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2611.40348v1#S1.F1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2611.40348v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2611.40348v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2611.40348v1#S1.p4.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2611.40348v1#S1.p6.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2611.40348v1#S1.p7.1)
- [S9] [2.1 Vision-Language-Action Models · 正文段落 10](https://arxiv.org/html/2611.40348v1#S2.SS1.p1.1)
- [S10] [2.2 Equivariant Architectures for Robotic · 正文段落 11](https://arxiv.org/html/2611.40348v1#S2.SS2.p1.1)
- [S11] [2.3 Symmetrization and Canonicalization · 正文段落 12](https://arxiv.org/html/2611.40348v1#S2.SS3.p1.1)
- [S12] [3 Preliminaries · 正文段落 13](https://arxiv.org/html/2611.40348v1#S3.p1.1)
- [S13] [3 Preliminaries · 正文段落 15](https://arxiv.org/html/2611.40348v1#S3.p3.1)
- [S14] [3 Preliminaries · 正文段落 21](https://arxiv.org/html/2611.40348v1#S3.p7.1)
- [S15] [4 Method · 正文段落 22](https://arxiv.org/html/2611.40348v1#S4.p1.1)
- [S16] [4 Method · 正文段落 23](https://arxiv.org/html/2611.40348v1#S4.F2)
- [S17] [5 Experiments · 正文段落 56](https://arxiv.org/html/2611.40348v1#S5.T1)
- [S18] [5 Experiments · 正文段落 57](https://arxiv.org/html/2611.40348v1#S5.T1.7.1)
- [S19] [5 Experiments · 正文段落 58](https://arxiv.org/html/2611.40348v1#S5.p1.1)
- [S20] [5.1 Experimental Setup · 正文段落 59](https://arxiv.org/html/2611.40348v1#S5.SS1.p1.1)
- [S21] [5.1 Experimental Setup · 正文段落 60](https://arxiv.org/html/2611.40348v1#S5.SS1.p2.1)
- [S22] [5.1 Experimental Setup · 正文段落 61](https://arxiv.org/html/2611.40348v1#S5.SS1.p3.1)
- [S23] [5.1 Experimental Setup · 正文段落 62](https://arxiv.org/html/2611.40348v1#S5.SS1.p4.1)
- [S24] [5.2 Simulation Experiments · 正文段落 63](https://arxiv.org/html/2611.40348v1#S5.SS2.p1.1)
- [S25] [5.2 Simulation Experiments · 正文段落 65](https://arxiv.org/html/2611.40348v1#S5.SS2.p3.1)
- [S26] [A. Equivariance Analysis of Existing VLA Model Architectures · 正文段落 84](https://arxiv.org/html/2611.40348v1#Sx2.p1.1)
- [S27] [A.1 CNN-based Policies · 正文段落 85](https://arxiv.org/html/2611.40348v1#Sx2.SSx1.p1.1)
- [S28] [B. Action Representations and Recovery · 正文段落 97](https://arxiv.org/html/2611.40348v1#Sx3.p1.1)
- [S29] [B. Action Representations and Recovery · 正文段落 99](https://arxiv.org/html/2611.40348v1#Sx3.T5.5)
- [S30] [B. Action Representations and Recovery · 正文段落 106](https://arxiv.org/html/2611.40348v1#Sx3.p4.2)
- [S31] [B. Action Representations and Recovery · 正文段落 108](https://arxiv.org/html/2611.40348v1#Sx3.p4.3)
- [S32] [C.4 Supplementary Simulation Results · 正文段落 144](https://arxiv.org/html/2611.40348v1#Sx4.T7.5.1)
- [S33] [C.4 Supplementary Simulation Results · 正文段落 148](https://arxiv.org/html/2611.40348v1#Sx4.T7.7)
- [S34] [D. Limitations and Future Works · 正文段落 164](https://arxiv.org/html/2611.40348v1#Sx5.p2.1)
- [S35] [D. Limitations and Future Works · 正文段落 165](https://arxiv.org/html/2611.40348v1#Sx5.p3.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Eq.Bot Model-Agnostic Canonicalization for Equivariant Robotic Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robotic manipulation is shifting from task-specific learning towards general-purpose vision-language-action (VLA) models. Despite their strong semantic generalization, these models remain sensitive to geometric transformations such as rotations. Existing approaches introduce equivariance through specialized architectures or symmetrization, often requiring network modifications or repeated policy evaluations. Meanwhile, heterogeneous action representations across VLA architectures further complicate maintaining geometric consistency. Inspired by human spatial reasoning, we propose EqBot, a model-agnostic canonicalization framework grounded in group equivariance for geometrically consistent robotic manipulation. EqBot aligns observations to a learned canonical frame, evaluates the base policy once, and recovers actions in the original coordinates through representation-specific mappings, preserving the policy's internal architecture. Experiments across four simulation benchmarks and three real-world tasks demonstrate improved manipulation performance across CNN- and Transformer-based policies of different scales while introducing modest inference overhead. The project website is available at: https://dj9425.github.io/Eq.Bot.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.40348v1
- Authors: Jian Deng, Yuandong Wang, Yangfu Zhu, Tao Feng, Tianyu Wo, Zhenzhou Shao
- Published: 2026-11-30T03:36:02Z
- Age days: 1

</details>
