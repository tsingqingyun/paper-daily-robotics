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
url: "https://arxiv.org/abs/2612.11628v1"
published: "2026-12-07T18:25:25Z"
age_days: 1
score: 41
created: 2026-12-09
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> SpaVLA 先根据画面和指令明确机器人该拿哪个物体、该放到哪里，再让动作模块利用这个答案生成动作。它用和示范轨迹对齐的空间问答来教模型解指代，并把几何特征送进视觉语言模型。

## 问题

认识几个物体都叫杯子，仍然解不了‘拿机器人右侧第二个杯子’。已有方法会加入三维位置或几何特征，也有方法用图像上的点和框来辅助定位。这里的瓶颈是把空间关系解成一个确定的操作目标，并让这个判断真的影响控制。[S3](https://arxiv.org/html/2612.11628v1#S1.p1.1) [S4](https://arxiv.org/html/2612.11628v1#S1.p2.1) [S5](https://arxiv.org/html/2612.11628v1#S1.p4.1)

### 用一个例子理解

理解用例（非论文实验）：输入几张工作台画面和‘把夹具放到离机器人最近的托盘’。模型按机器人与各托盘的空间关系选出一个托盘，动作专家结合这个答案和画面生成抓起、移向该托盘、松开的动作。

## 创新点或方法

SpaVLA 把 VGGT 提取的几何线索和视觉语义特征融合。训练时先用空间问答和通用视觉问答练理解，再让空间问答和动作预测共同训练。ManiSpatial-565K 中，场景问答对应具体帧，操作问答对齐同一条示范的动作窗口。标注可以参考轨迹终点，动作预测只看当前观测。执行时，视觉语言模型从当前多视角 RGB 和指令解出目标或目的地，动作专家通过逐层共享注意力读取包含答案的表征和场景线索，输出连续动作。[S2](https://arxiv.org/html/2612.11628v1#S0.F1)[S5](https://arxiv.org/html/2612.11628v1#S1.p4.1)[S8](https://arxiv.org/html/2612.11628v1#S1.I1.i3)[S12](https://arxiv.org/html/2612.11628v1#S3.F2) [S13](https://arxiv.org/html/2612.11628v1#S3.p1.1) [S14](https://arxiv.org/html/2612.11628v1#S3.SS3.SSS0.Px1.p1.1) [S15](https://arxiv.org/html/2612.11628v1#S3.SS3.SSS0.Px2.p1.1)

### 方法如何工作

1. 从示范里建立场景问答和操作问答，把空间关系与正确的操作目标挂到实际观测和动作窗口上。
2. 先训练模型结合视觉和几何特征回答空间问题，让它能根据场景消解指代。
3. 再联合训练空间问答和动作预测，让动作专家学会把已解出的目标用于控制。
4. 执行时生成具体空间答案，动作专家结合答案和场景特征，预测接下来一小段连续动作。

### 必要术语

- 轨迹对齐问答：给示范中的具体帧或动作窗口配上空间问答；在本文中把指代判断同已记录动作对应起来。
- 空间答案：把相对位置指令解成具体对象或目的地；在本文中直接给动作专家提供选择依据。
- 动作专家：生成连续控制指令的模块；在本文中同时读取场景线索和空间答案的表征。

## 证据

同一检查点在 MMSI-Bench 和 MindCube 的问答准确率为 48.6% 和 95.1%。仿真操作中，Google Robot 的 Visual Matching 成功率为 83.1%，20 项 SimplerEnv-Spatial 的平均成功率为 65.6%，最强适配基线 InternVLA-M1 为 37.3%。[S6](https://arxiv.org/html/2612.11628v1#S1.p5.1)[S9](https://arxiv.org/html/2612.11628v1#S1.I1.i4)[S18](https://arxiv.org/html/2612.11628v1#S5.T2.7.1) [S19](https://arxiv.org/html/2612.11628v1#S5.T2) [S20](https://arxiv.org/html/2612.11628v1#S5.T2.14.1) 最终配置省去答案后，空间操作成功率为 58.4%。[S27](https://arxiv.org/html/2612.11628v1#S5.T3)[S28](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px1.p2.p1.1) Franka 真机上，面包重新排列且视角部分被挡时，SpaVLA 成功率为 83.3%，π₀.₅ 和 InstructVLA 分别为 44.4% 和 55.6%。[S22](https://arxiv.org/html/2612.11628v1#S5.F6) [S23](https://arxiv.org/html/2612.11628v1#S5.SS2.p1.1) [S24](https://arxiv.org/html/2612.11628v1#S5.SS2.p2.1)

## 局限

作者指出，每回合通常复用一个空间答案，开头选错后缺少重判机会，且真机只覆盖一种 Franka 设置。[S35](https://arxiv.org/html/2612.11628v1#A6.p1.1) 作者报告反事实答案干预会改变目标选择，因果证据针对所测干预条件。整个方法对基线的优势还混合了数据、几何特征和训练顺序的影响。[S6](https://arxiv.org/html/2612.11628v1#S1.p5.1)[S28](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px1.p2.p1.1)

- **判断**：值得读到答案如何进入动作专家，以及干预答案后动作如何变化，这比单看空间问答分数更能解释它怎么工作。

## 研究关联

如果指令执行容易错在选对象，可以让模型输出一个可直接检查的目标答案，再干预这个答案，观察机器人是否跟着改选。这样可以把‘理解错了’和‘理解对了但手没做对’变成两个能分别检验的问题。

### 下一步读哪里

对照 [S13](https://arxiv.org/html/2612.11628v1#S3.p1.1) [S14](https://arxiv.org/html/2612.11628v1#S3.SS3.SSS0.Px1.p1.1) [S15](https://arxiv.org/html/2612.11628v1#S3.SS3.SSS0.Px2.p1.1) 检查示范如何和问题配对，用 [S27](https://arxiv.org/html/2612.11628v1#S5.T3) [S28](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px1.p2.p1.1) [S29](https://arxiv.org/html/2612.11628v1#S5.T4) [S30](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px3.p1.1) [S31](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px4.p1.1) 区分答案条件、几何输入及训练顺序的对照。再查反事实答案替换时，作者如何判定机器人是否实际改选了目标。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：41
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.11628v1
- 获取时间：2026-12-09T00:12:46.955184+00:00
- [S1] [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation · 正文段落 1](https://arxiv.org/html/2612.11628v1#p1.pic1.abstract1.1)
- [S2] [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation · 正文段落 2](https://arxiv.org/html/2612.11628v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.11628v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.11628v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.11628v1#S1.p4.1)
- [S6] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.11628v1#S1.p5.1)
- [S7] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.11628v1#S1.I1.i2)
- [S8] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.11628v1#S1.I1.i3)
- [S9] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.11628v1#S1.I1.i4)
- [S10] [Spatial reasoning in multimodal language models. · 正文段落 13](https://arxiv.org/html/2612.11628v1#S2.SS0.SSS0.Px1.p1.1)
- [S11] [Spatially enhanced VLA policies. · 正文段落 14](https://arxiv.org/html/2612.11628v1#S2.SS0.SSS0.Px2.p1.1)
- [S12] [3 Method · 正文段落 15](https://arxiv.org/html/2612.11628v1#S3.F2)
- [S13] [3 Method · 正文段落 16](https://arxiv.org/html/2612.11628v1#S3.p1.1)
- [S14] [Supervision and objectives. · 正文段落 25](https://arxiv.org/html/2612.11628v1#S3.SS3.SSS0.Px1.p1.1)
- [S15] [Stage 1: Spatial understanding enhancement. · 正文段落 28](https://arxiv.org/html/2612.11628v1#S3.SS3.SSS0.Px2.p1.1)
- [S16] [5 Experiments · 正文段落 39](https://arxiv.org/html/2612.11628v1#S5.p1.1)
- [S17] [5 Experiments · 正文段落 40](https://arxiv.org/html/2612.11628v1#S5.T2)
- [S18] [5 Experiments · 正文段落 41](https://arxiv.org/html/2612.11628v1#S5.T2.7.1)
- [S19] [5 Experiments · 正文段落 42](https://arxiv.org/html/2612.11628v1#S5.T2)
- [S20] [5 Experiments · 正文段落 43](https://arxiv.org/html/2612.11628v1#S5.T2.14.1)
- [S21] [5 Experiments · 正文段落 44](https://arxiv.org/html/2612.11628v1#S5.F5)
- [S22] [5.2 Real-World Generalization · 正文段落 48](https://arxiv.org/html/2612.11628v1#S5.F6)
- [S23] [5.2 Real-World Generalization · 正文段落 49](https://arxiv.org/html/2612.11628v1#S5.SS2.p1.1)
- [S24] [5.2 Real-World Generalization · 正文段落 50](https://arxiv.org/html/2612.11628v1#S5.SS2.p2.1)
- [S25] [5.2 Real-World Generalization · 正文段落 51](https://arxiv.org/html/2612.11628v1#S5.SS2.p3.1)
- [S26] [Geometric representations. · 正文段落 54](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px1.p1.1)
- [S27] [Geometric representations. · 正文段落 55](https://arxiv.org/html/2612.11628v1#S5.T3)
- [S28] [Geometric representations. · 正文段落 56](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px1.p2.p1.1)
- [S29] [Geometric representations. · 正文段落 58](https://arxiv.org/html/2612.11628v1#S5.T4)
- [S30] [Training schedule. · 正文段落 61](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px3.p1.1)
- [S31] [Progressive training versus joint training from the outset. · 正文段落 62](https://arxiv.org/html/2612.11628v1#S5.SS3.SSS0.Px4.p1.1)
- [S32] [Appendix · 正文段落 80](https://arxiv.org/html/2612.11628v1#Ax1.p1.1)
- [S33] [Progressive training versus joint training from the outset. · 正文段落 96](https://arxiv.org/html/2612.11628v1#A1.SS2.SSS0.Px4.p1.1)
- [S34] [A.3 Ablations and Failure Analysis · 正文段落 109](https://arxiv.org/html/2612.11628v1#A1.T13)
- [S35] [Appendix F Limitations · 正文段落 214](https://arxiv.org/html/2612.11628v1#A6.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/SpaVLA From Explicit 3D Spatial Understanding to Robotic Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) models inherit rich semantic knowledge from pretrained vision-language models (VLMs), yet developing 3D spatial understanding and using it to guide action generation remain challenging. We propose SpaVLA, a spatially enhanced VLA model that connects geometric perception to action generation through explicit, manipulation-relevant 3D spatial understanding. To provide manipulation-relevant spatial supervision, we construct ManiSpatial-565K, a trajectory-aligned 3D spatial question-answering (QA) dataset covering scene-level geometry and target-disambiguating manipulation instructions. Complementing this supervision, a 3D-aware module fuses geometric representations into SpaVLA's VLM backbone, while a progressive training strategy aligns the resulting spatial understanding with robotic control. At execution time, the VLM resolves spatial instructions into explicit target- or destination-level answers that directly condition the action expert. To evaluate how well this spatial understanding supports manipulation, we further introduce SimplerEnv-Spatial, a 20-task benchmark for spatial referring and reasoning. SpaVLA achieves 48.6% on MMSI-Bench and 95.1% on MindCube, with manipulation success rates of 83.1% on Google Robot under SimplerEnv's Visual Matching and 65.6% on SimplerEnv-Spatial. Real-world experiments further demonstrate spatial instruction following under object rearrangement, destination relocation, and illumination changes. SpaVLA also serves as an effective System 1 executor for large-model planners in multi-step manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.11628v1
- Authors: Bin Wang, Xinyi Chen, Mengchen Ma, Pingrui Zhang, Weipeng Zhong, Xiaoxu Xu, Jingli Lin, Shuai Yang, Jiafei Cao, Jingbo Wang, Kailin Li, Weinan Zhang
- Published: 2026-12-07T18:25:25Z
- Age days: 1

</details>
