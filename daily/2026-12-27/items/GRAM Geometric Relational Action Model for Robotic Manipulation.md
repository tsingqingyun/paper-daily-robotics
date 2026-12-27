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
url: "https://arxiv.org/abs/2612.40603v1"
published: "2026-12-24T08:50:32Z"
age_days: 2
score: 41
created: 2026-12-27
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# GRAM: Geometric Relational Action Model for Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> GRAM 发现，机器人即使拿到了深度信息，也可能只凭预测的未来画面决定怎么动。它要求模型先表示手在哪里、要抓放在哪里、两者相差多少，再把这些关系变成候选动作轨迹，让几何信息真正参与控制。

## 问题

预测目标画面再反推动作，在熟悉的桌面布局中很好用。但桌面升高、物体被垫起时，相似的画面可能需要完全不同的三维动作。作者怀疑，从二维视觉线索直接猜动作更容易学，所以即使把几何特征拼进输入，策略也可能继续忽略它们。

### 用一个例子理解

理解用例（非论文实验）：让机器人把杯子放进被几本书垫高的盒子。模型看到杯子和盒子后，估计手到杯子的位移、抓住杯子后到释放位置的高度差，生成先抬高手再横移的候选轨迹，随后输出具体关节动作。

## 创新点或方法

GRAM 保留未来视觉目标，同时把几何信息加工成动作生成器容易使用的形式。训练时，从示范中取得当前双手位置，以及抓取、释放发生时的手部位置，监督不同的内部表示。接着让模型预测操作手到这些目标的位移，再用示范中抽取的未来手部轨迹监督动作提案。推理时，模型根据当前观测估计这些关系，用候选轨迹和视觉目标共同指导动作生成，不需要预先知道真实抓放坐标。[S9](https://arxiv.org/html/2612.40603v1#S3.SS3.p1.1) [S10](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.3) [S11](https://arxiv.org/html/2612.40603v1#S3.E8) [S12](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.4) [S13](https://arxiv.org/html/2612.40603v1#S3.E9) [S14](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.5) [S15](https://arxiv.org/html/2612.40603v1#S3.E10) [S16](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.6) [S17](https://arxiv.org/html/2612.40603v1#S3.E11) [S18](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.7)

### 方法如何工作

1. 从当前观测提取几何特征，同时预测任务完成方向上的未来视觉目标，保留两种控制线索。
2. 分别估计当前双手位置和未来抓放位置，让模型明确哪些空间位置与任务有关。
3. 计算并学习操作手到目标的相对位移，使桌面或物体高度变化直接反映到动作依据中。
4. 把关系表示解码为未来手部轨迹提案，用示范轨迹中的采样点约束提案质量。
5. 让动作生成器结合轨迹提案与视觉目标输出动作序列，实际执行后再根据新观测继续决策。

### 必要术语

- 视觉目标：模型预测的未来画面或其特征；为动作生成提供任务应当走向何处的线索。
- 捷径学习：模型依赖训练中容易奏效、换条件就可能失效的线索；本文关注对二维视觉目标的过度依赖。
- 动作提案：根据空间关系预测的一段手部运动草案；为最终动作生成提供几何指导。

## 证据

最关键的诊断是替换特征。把另一条轨迹的几何特征换给直接拼接几何信息的 DIAL，动作和成功率变化很小，替换视觉目标却影响明显[S35](https://arxiv.org/html/2612.40603v1#S5.SS3.p2.1)。在桌面降低 10 厘米的仿真消融中，DIAL 成功率为 31.0%，加入几何特征后为 35.5%，训练时随机屏蔽视觉目标后为 55.0%，GRAM 达到 69.0%[S36](https://arxiv.org/html/2612.40603v1#S5.SS3.p3.1)。IRON 真机上，改变桌高时 GRAM 与 DIAL 的成功率为 66% 和 38%，改变物体与容器相对高度时为 78% 和 40%[S25](https://arxiv.org/html/2612.40603v1#S5.SS1.p2.1)[S29](https://arxiv.org/html/2612.40603v1#S5.T2.6.1)。

## 局限

作者明确指出，即使使用双目深度，在最大空间偏移下成功率仍低于 50%[S37](https://arxiv.org/html/2612.40603v1#S5a.p1.1)。特征替换能说明模型对哪些输入敏感，但仍不足以证明作者假设的优化难度差异是形成捷径的唯一原因。真机每种配置也只有 10 次试验[S25](https://arxiv.org/html/2612.40603v1#S5.SS1.p2.1)。

- **判断**：这篇最值得细读的是特征替换实验和几何监督设计，它们把“模型有三维输入”和“模型会据此调整动作”区分得很清楚。

## 研究关联

给模型增加深度图后，最先应该验证的是它有没有使用这些信息。逐类替换输入，再观察动作变化和闭环成功率，是一个可复用的诊断方法。如果额外信息被忽略，可以尝试直接监督它与控制相关的中间结果。

### 下一步读哪里

先看 [S35](https://arxiv.org/html/2612.40603v1#S5.SS3.p2.1) [S36](https://arxiv.org/html/2612.40603v1#S5.SS3.p3.1) 理解作者如何发现捷径，再回读 [S9](https://arxiv.org/html/2612.40603v1#S3.SS3.p1.1) [S10](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.3) [S11](https://arxiv.org/html/2612.40603v1#S3.E8) [S12](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.4) [S13](https://arxiv.org/html/2612.40603v1#S3.E9) [S14](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.5) [S15](https://arxiv.org/html/2612.40603v1#S3.E10) [S16](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.6) [S17](https://arxiv.org/html/2612.40603v1#S3.E11) [S18](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.7) 的监督目标。最后对照 [S20](https://arxiv.org/html/2612.40603v1#S4.T1.8.1)[S24](https://arxiv.org/html/2612.40603v1#S5.SS1.p1.1)，注意官方基准和几何基准使用了不同的训练数据配置。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：41
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.40603v1
- 获取时间：2026-12-27T02:30:24.677696+00:00
- [S1] [GRAM: Geometric Relational Action Model for Robotic Manipulation · 正文段落 1](https://arxiv.org/html/2612.40603v1#abstract1.1)
- [S2] [GRAM: Geometric Relational Action Model for Robotic Manipulation · 正文段落 2](https://arxiv.org/html/2612.40603v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.40603v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.40603v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.40603v1#S1.I1.i3)
- [S6] [3 The Proposed Method · 正文段落 17](https://arxiv.org/html/2612.40603v1#S3.p1.1)
- [S7] [3.1 Preliminary · 正文段落 18](https://arxiv.org/html/2612.40603v1#S3.SS1.p1.1)
- [S8] [3.2 Geometric Relational Action Model · 正文段落 41](https://arxiv.org/html/2612.40603v1#S3.SS2.p8.4)
- [S9] [3.3 Training Objective · 正文段落 42](https://arxiv.org/html/2612.40603v1#S3.SS3.p1.1)
- [S10] [3.3 Training Objective · 正文段落 43](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.3)
- [S11] [3.3 Training Objective · 正文段落 44](https://arxiv.org/html/2612.40603v1#S3.E8)
- [S12] [3.3 Training Objective · 正文段落 45](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.4)
- [S13] [3.3 Training Objective · 正文段落 46](https://arxiv.org/html/2612.40603v1#S3.E9)
- [S14] [3.3 Training Objective · 正文段落 47](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.5)
- [S15] [3.3 Training Objective · 正文段落 48](https://arxiv.org/html/2612.40603v1#S3.E10)
- [S16] [3.3 Training Objective · 正文段落 49](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.6)
- [S17] [3.3 Training Objective · 正文段落 50](https://arxiv.org/html/2612.40603v1#S3.E11)
- [S18] [3.3 Training Objective · 正文段落 51](https://arxiv.org/html/2612.40603v1#S3.SS3.p2.7)
- [S19] [4 Benchmark for Spatial Generalization · 正文段落 55](https://arxiv.org/html/2612.40603v1#S4.T1)
- [S20] [4 Benchmark for Spatial Generalization · 正文段落 56](https://arxiv.org/html/2612.40603v1#S4.T1.8.1)
- [S21] [4 Benchmark for Spatial Generalization · 正文段落 58](https://arxiv.org/html/2612.40603v1#S4.p2.1)
- [S22] [4 Benchmark for Spatial Generalization · 正文段落 61](https://arxiv.org/html/2612.40603v1#S4.p5.1)
- [S23] [4 Benchmark for Spatial Generalization · 正文段落 62](https://arxiv.org/html/2612.40603v1#S4.p6.1)
- [S24] [5.1 Experimental Setups · 正文段落 63](https://arxiv.org/html/2612.40603v1#S5.SS1.p1.1)
- [S25] [5.1 Experimental Setups · 正文段落 64](https://arxiv.org/html/2612.40603v1#S5.SS1.p2.1)
- [S26] [5.1 Experimental Setups · 正文段落 65](https://arxiv.org/html/2612.40603v1#S5.SS1.p3.1)
- [S27] [5.1 Experimental Setups · 正文段落 66](https://arxiv.org/html/2612.40603v1#S5.F5)
- [S28] [5.1 Experimental Setups · 正文段落 67](https://arxiv.org/html/2612.40603v1#S5.T2)
- [S29] [5.1 Experimental Setups · 正文段落 68](https://arxiv.org/html/2612.40603v1#S5.T2.6.1)
- [S30] [5.1 Experimental Setups · 正文段落 69](https://arxiv.org/html/2612.40603v1#S5.F6)
- [S31] [5.1 Experimental Setups · 正文段落 70](https://arxiv.org/html/2612.40603v1#S5.F7)
- [S32] [5.2 Main Comparisons · 正文段落 71](https://arxiv.org/html/2612.40603v1#S5.SS2.p1.1)
- [S33] [5.2 Main Comparisons · 正文段落 72](https://arxiv.org/html/2612.40603v1#S5.SS2.p2.1)
- [S34] [5.3 Analysis and Ablation Experiments · 正文段落 74](https://arxiv.org/html/2612.40603v1#S5.SS3.p1.1)
- [S35] [5.3 Analysis and Ablation Experiments · 正文段落 75](https://arxiv.org/html/2612.40603v1#S5.SS3.p2.1)
- [S36] [5.3 Analysis and Ablation Experiments · 正文段落 76](https://arxiv.org/html/2612.40603v1#S5.SS3.p3.1)
- [S37] [E Limitations · 正文段落 111](https://arxiv.org/html/2612.40603v1#S5a.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/GRAM Geometric Relational Action Model for Robotic Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40603v1
- Authors: Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
- Published: 2026-12-24T08:50:32Z
- Age days: 2

</details>
