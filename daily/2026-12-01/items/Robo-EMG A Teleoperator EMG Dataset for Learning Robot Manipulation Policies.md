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
url: "https://arxiv.org/abs/2611.39508v1"
published: "2026-11-29T10:03:06Z"
age_days: 1
score: 42
created: 2026-12-01
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Robo-EMG 用遥操作员的肌电信号给机器人策略加一道训练题：除了学示范动作，还要从常规观测中预测对应的肌电特征。部署时移除这道预测分支，机器人照常用图像、指令和自身状态出动作。

## 问题

常见遥操作示范记下机器人看到了什么、做了什么，却没记录操作者在伸手和抓握时的肌肉活动。作者想检验这类信号能不能补充动作监督。难点是，就算两路信号共用时间轴，某段肌肉活动和对应的机器人动作也未必出现在同一时刻。[S3](https://arxiv.org/html/2611.39508v1#S1.p1.1)[S4](https://arxiv.org/html/2611.39508v1#S1.p2.1)

### 用一个例子理解

理解用例（非论文实验）：遥操作员让机械臂夹起薄海绵，采集时同时记录图像、夹爪命令和手臂肌电。训练用对齐后的肌电片段生成标签，要求共享特征既能支持输出夹爪动作，也能预测该标签。部署时只给图像、指令和机器人状态，输出仍是一段机械臂和夹爪动作。

## 创新点或方法

Robo-EMG 在不同肌电窗口长度和时间偏移上，用多种互信息估计器找与动作关联较强的对齐方式。对齐后的肌电转成频谱图，由预训练并冻结的掩码自编码器压成向量。训练 VLA 时，让动作专家继续学示范动作，同时从视觉语言特征预测对应每段动作起点的肌电向量。两项误差一起训练共享表示。推理时拆掉肌电预测头，动作路径照常工作。[S6](https://arxiv.org/html/2611.39508v1#S1.p4.1)[S11](https://arxiv.org/html/2611.39508v1#S2.F2)[S14](https://arxiv.org/html/2611.39508v1#S3.p2.1)[S35](https://arxiv.org/html/2611.39508v1#A4.SS2.p1.1)–[S40](https://arxiv.org/html/2611.39508v1#A4.SS2.p6.1)

### 方法如何工作

1. 同步记录机器人观测、动作和肌电，让每段动作都有可回查的生理信号。[S16](https://arxiv.org/html/2611.39508v1#S3.SS1.p2.1)–[S18](https://arxiv.org/html/2611.39508v1#S3.SS1.p4.1)
2. 比较不同长度和偏移的肌电窗口，用多种互信息估计器的共识确定取哪一段。[S6](https://arxiv.org/html/2611.39508v1#S1.p4.1)[S14](https://arxiv.org/html/2611.39508v1#S3.p2.1)
3. 用冻结的频谱编码器把选中的肌电窗口变成向量，作为辅助预测标签。[S6](https://arxiv.org/html/2611.39508v1#S1.p4.1)[S11](https://arxiv.org/html/2611.39508v1#S2.F2)
4. 让共享特征同时支持动作生成和标签预测。部署时删去辅助分支，保留训练后的动作策略。[S11](https://arxiv.org/html/2611.39508v1#S2.F2)[S35](https://arxiv.org/html/2611.39508v1#A4.SS2.p1.1)–[S40](https://arxiv.org/html/2611.39508v1#A4.SS2.p6.1)

### 必要术语

- 表面肌电（EMG）：从皮肤表面记录的肌肉电活动；文中把遥操作员的肌电用作训练标签来源。
- 互信息：衡量两组数据有多少统计依赖；本文用它比较肌电与动作的时间对齐方式。
- 掩码频谱自编码器：通过重建被遮住的频谱内容学出特征；本文用其编码器产生肌电预测目标。

## 证据

同一 π₀.₅ 骨干在 ALOHA 上测试九项任务，每项 50 次，以满足任务完成条件的比例计分。仅学动作、额外预测逐通道激活、额外预测编码向量的平均成功率分别为 40.9%、47.1%、58.9%。[S19](https://arxiv.org/html/2611.39508v1#S4.p1.1)–[S24](https://arxiv.org/html/2611.39508v1#S4.T2.5) 五项真机任务的对齐对照中，按任务选窗口得 68.0%，两个固定窗口得 58.4% 和 53.6%。[S28](https://arxiv.org/html/2611.39508v1#S4.SS2.p3.1) 摘要还报告遮挡、其他骨干和仿真视觉扰动下有收益，节选未给出这些比较的具体增幅。

## 局限

互信息衡量统计依赖，无法说明肌电领先或直接导致了动作，也无法证明模型学到了施力。作者的权重对照显示，辅助损失加得过重时收益会减弱。[S25](https://arxiv.org/html/2611.39508v1#S4.SS2.p2.1) 我会核查对齐参数能否跨操作者沿用，以及打乱肌电对应关系的对照能保留多少收益。

- **判断**：值得读到对齐和损失权重实验，因为它们直接检验了额外监督该怎么接进原有动作训练。

## 研究关联

采集时能测、部署时难测的信号，也可以拿来训练。这个思路适用于额外信号与动作阶段有稳定联系、而常规观测保留了可学习线索的情况。时间对齐本身值得当成实验变量。

### 下一步读哪里

从 [S23](https://arxiv.org/html/2611.39508v1#S4.T2)[S24](https://arxiv.org/html/2611.39508v1#S4.T2.5)[S28](https://arxiv.org/html/2611.39508v1#S4.SS2.p3.1) 核对窗口和偏移如何按任务选，再查选择时有没有隔离验证数据、是否按操作者留出测试。用 [S25](https://arxiv.org/html/2611.39508v1#S4.SS2.p2.1)[S36](https://arxiv.org/html/2611.39508v1#A4.E16) 检查辅助损失的权重和主动作目标如何平衡。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：42
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2611.39508v1
- 获取时间：2026-12-01T05:14:51.232853+00:00
- [S1] [Robo-EMG: A Teleoperator EMG Dataset for Learning Robot Manipulation Policies · 正文段落 1](https://arxiv.org/html/2611.39508v1#abstract1.1)
- [S2] [1 Introduction · 正文段落 2](https://arxiv.org/html/2611.39508v1#S1.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2611.39508v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2611.39508v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2611.39508v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2611.39508v1#S1.p4.1)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2611.39508v1#S1.p5.1)
- [S8] [2 Related Work · 正文段落 8](https://arxiv.org/html/2611.39508v1#S2.p1.1)
- [S9] [2 Related Work · 正文段落 9](https://arxiv.org/html/2611.39508v1#S2.p2.1)
- [S10] [2 Related Work · 正文段落 10](https://arxiv.org/html/2611.39508v1#S2.p3.1)
- [S11] [2 Related Work · 正文段落 11](https://arxiv.org/html/2611.39508v1#S2.F2)
- [S12] [2 Related Work · 正文段落 12](https://arxiv.org/html/2611.39508v1#S2.p4.1)
- [S13] [3 Method · 正文段落 13](https://arxiv.org/html/2611.39508v1#S3.p1.1)
- [S14] [3 Method · 正文段落 14](https://arxiv.org/html/2611.39508v1#S3.p2.1)
- [S15] [3.1 Synchronized Multimodal Data Collection · 正文段落 15](https://arxiv.org/html/2611.39508v1#S3.SS1.p1.1)
- [S16] [3.1 Synchronized Multimodal Data Collection · 正文段落 16](https://arxiv.org/html/2611.39508v1#S3.SS1.p2.1)
- [S17] [3.1 Synchronized Multimodal Data Collection · 正文段落 17](https://arxiv.org/html/2611.39508v1#S3.SS1.p3.1)
- [S18] [3.1 Synchronized Multimodal Data Collection · 正文段落 18](https://arxiv.org/html/2611.39508v1#S3.SS1.p4.1)
- [S19] [4 Experiments · 正文段落 53](https://arxiv.org/html/2611.39508v1#S4.p1.1)
- [S20] [4 Experiments · 正文段落 54](https://arxiv.org/html/2611.39508v1#S4.p2.1)
- [S21] [4 Experiments · 正文段落 55](https://arxiv.org/html/2611.39508v1#S4.p3.1)
- [S22] [4.2 Real-World Manipulation Experiments · 正文段落 57](https://arxiv.org/html/2611.39508v1#S4.SS2.p1.1)
- [S23] [4.2 Real-World Manipulation Experiments · 正文段落 58](https://arxiv.org/html/2611.39508v1#S4.T2)
- [S24] [4.2 Real-World Manipulation Experiments · 正文段落 59](https://arxiv.org/html/2611.39508v1#S4.T2.5)
- [S25] [4.2 Real-World Manipulation Experiments · 正文段落 60](https://arxiv.org/html/2611.39508v1#S4.SS2.p2.1)
- [S26] [4.2 Real-World Manipulation Experiments · 正文段落 61](https://arxiv.org/html/2611.39508v1#S4.T3)
- [S27] [4.2 Real-World Manipulation Experiments · 正文段落 62](https://arxiv.org/html/2611.39508v1#S4.T3.5)
- [S28] [4.2 Real-World Manipulation Experiments · 正文段落 63](https://arxiv.org/html/2611.39508v1#S4.SS2.p3.1)
- [S29] [4.2 Real-World Manipulation Experiments · 正文段落 64](https://arxiv.org/html/2611.39508v1#S4.T4)
- [S30] [4.2 Real-World Manipulation Experiments · 正文段落 65](https://arxiv.org/html/2611.39508v1#S4.T4.5)
- [S31] [4.2 Real-World Manipulation Experiments · 正文段落 67](https://arxiv.org/html/2611.39508v1#S4.T5)
- [S32] [A.4 Participant Preparation and EMG Quality Control · 正文段落 92](https://arxiv.org/html/2611.39508v1#A1.SS4.p1.1)
- [S33] [A.4 Participant Preparation and EMG Quality Control · 正文段落 94](https://arxiv.org/html/2611.39508v1#A1.SS4.p3.1)
- [S34] [Appendix D VLA Auxiliary Supervision and Training Details · 正文段落 141](https://arxiv.org/html/2611.39508v1#A4.p1.1)
- [S35] [D.2 Joint Objective and Training Procedure · 正文段落 148](https://arxiv.org/html/2611.39508v1#A4.SS2.p1.1)
- [S36] [D.2 Joint Objective and Training Procedure · 正文段落 149](https://arxiv.org/html/2611.39508v1#A4.E16)
- [S37] [D.2 Joint Objective and Training Procedure · 正文段落 150](https://arxiv.org/html/2611.39508v1#A4.SS2.p3.1)
- [S38] [D.2 Joint Objective and Training Procedure · 正文段落 151](https://arxiv.org/html/2611.39508v1#A4.SS2.p4.1)
- [S39] [D.2 Joint Objective and Training Procedure · 正文段落 152](https://arxiv.org/html/2611.39508v1#A4.SS2.p5.1)
- [S40] [D.2 Joint Objective and Training Procedure · 正文段落 153](https://arxiv.org/html/2611.39508v1#A4.SS2.p6.1)
- [S41] [D.2 Joint Objective and Training Procedure · 正文段落 154](https://arxiv.org/html/2611.39508v1#A4.SS2.p7.1)
- [S42] [D.2 Joint Objective and Training Procedure · 正文段落 155](https://arxiv.org/html/2611.39508v1#A4.E17)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Robo-EMG A Teleoperator EMG Dataset for Learning Robot Manipulation Policies.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) policies learn from robot observations and demonstrated actions, but typically overlook the muscle activity of the human operator during teleoperation. We investigate whether electromyography (EMG) can provide complementary supervision for VLA learning without requiring physiological measurements at inference. We introduce Robo-EMG, a dataset of 5,500 human-teleoperated demonstrations across 35 real-world and simulated manipulation tasks, pairing eight-channel EMG with robot observations and actions. To identify informative relationships between muscle activity and robot behavior, we analyze EMG-action dependence across temporal windows and offsets using a consensus of mutual-information estimators. We then use the aligned EMG windows to construct learned representations through a masked spectrogram autoencoder. An auxiliary prediction head supervises the VLM's multimodal features by predicting these EMG representations alongside the original action-learning objective. Across nine real-world manipulation tasks, EMG supervision improves mean success from 40.9% to 58.9%. We further observe improvements under camera occlusion, across VLA backbones, and in simulated evaluations under clean and perturbed visual conditions. These results demonstrate the potential of human physiological activity as training-only supervision for robotic manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39508v1
- Authors: Anupam Pani, Wenbo Li, Jiahao Zhang, Yuxian Li, Huang Jiangzixuan, Agastya Krish Baliga, Yanchao Yang
- Published: 2026-11-29T10:03:06Z
- Age days: 1

</details>
