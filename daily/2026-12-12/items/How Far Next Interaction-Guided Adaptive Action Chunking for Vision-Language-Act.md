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
url: "https://arxiv.org/abs/2612.16123v1"
published: "2026-12-10T04:53:33Z"
age_days: 1
score: 38
created: 2026-12-12
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> IGAC 让机器人根据动作候选的分歧和实际抓取反馈，决定一段预测动作该执行几步。动作仍由原策略给出，IGAC 改的是何时重新观察和规划。

## 问题

VLA 一次预测多步，通常先执行其中几步再看新画面。固定得太长，夹爪抓空后仍可能继续搬运。固定得太短，相邻两次预测可能选中不同的运动方式，动作接不顺。同一个任务的接近、接触和持物阶段也需要不同的反馈频率。候选动作彼此一致，仅说明模型给出的方案相似，无法告诉机器人刚才是否真的抓住了东西。[S3](https://arxiv.org/html/2612.16123v1#S1.p1.1) [S4](https://arxiv.org/html/2612.16123v1#S1.p2.1)

### 用一个例子理解

理解用例（非论文实验）｜输入是一条抓薄海绵的指令、当前画面和夹爪读数。机械臂在空中接近时，候选路径一致，可以多走几步。闭合后若持物证据变弱，IGAC 就缩短下一段搬运动作，输出是原候选中更短的一截，机器人更早取得下一帧反馈。

## 创新点或方法

IGAC 用成功开发回合校准平移、旋转和夹爪指令的分歧尺度。推理时并行采样，把逐步分歧变成执行代价，在夹爪切换和小幅运动附近提高代价。从固定的第零号候选取前缀，在预算和长度下界约束下尽量取长。夹爪反馈和腕部图像进入隐半马尔可夫模型，估计交互阶段及持续时间，再据此调预算和下界。状态稳定且分歧小时可以多走几步，发现失配时就尽早再看。新反馈作用在下一次规划。主策略冻结，IGAC 用日志做统计校准，无需额外训练神经网络。[S5](https://arxiv.org/html/2612.16123v1#S1.p3.1) [S7](https://arxiv.org/html/2612.16123v1#S1.F2) [S13](https://arxiv.org/html/2612.16123v1#S3.SS2.p1.1) [S14](https://arxiv.org/html/2612.16123v1#S3.SS3.p4.1) [S15](https://arxiv.org/html/2612.16123v1#S3.SS5.p2.1) [S18](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS2.p1.1)

### 方法如何工作

1. 在同一观测下生成多个动作块，逐步比较平移、旋转和夹爪指令，找出分歧集中的位置。
2. 用成功回合校准各类分歧，并提高关键动作附近的代价，让执行长度对交互敏感。
3. 从夹爪宽度、末端运动和腕部图像估计当前阶段及其持续时间，判断上次动作是否可能失配。
4. 据估计调整预算和下界，从第零号候选截取可执行前缀，到下一次规划时用新观测更新判断。

### 必要术语

- 执行前缀：从动作块开头连续取出的一段；长度决定机器人何时重新观察。
- 隐半马尔可夫模型（HSMM）：从可见线索估计看不见的状态，并显式描述状态会持续多久；这里用它估计抓取阶段和失配。

## 证据

同用 GR00T N1.5，LIBERO 平均成功率从默认固定长度的 90.9% 到 93.2%，高于 AAC 的 92.6%。RoboCasa 从 57.6% 到 61.9%，略低于 AutoHorizon 的 62.1%。LIBERO-Pro 强位置扰动下，GR00T 各方法在最高一档均为 0%。PiPER 真机做放香蕉、叠杯和叠方块，每项每方法 20 次。IGAC 成功 48/60 次，原策略 39/60，AutoHorizon 47/60。真机结果说明这套调度可在所测任务中使用，与最接近的基线只差一次成功。[S20](https://arxiv.org/html/2612.16123v1#S4.T1.5.1) [S23](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS3.Px3.p1.1) [S28](https://arxiv.org/html/2612.16123v1#S4.T2.5.1) [S34](https://arxiv.org/html/2612.16123v1#S4.F7) [S36](https://arxiv.org/html/2612.16123v1#S4.SS2.SSS1.p1.1) [S37](https://arxiv.org/html/2612.16123v1#S4.SS2.SSS3.p1.1)

## 局限

作者指出，抓空的视觉判别依赖人工先验，并行采样和腕部编码也会增加单次调用延迟。[S40](https://arxiv.org/html/2612.16123v1#S5.p3.1) 我会核查在相同墙钟时间预算下，缩短动作前缀是否仍带来更快反馈，以及成功率增益中有多少来自交互估计本身。

- **判断**：值得读方法第 3 节和主结果表。重点看阶段估计如何变成预算和长度下界，以及这种调度在哪些任务组赢过固定长度。

## 研究关联

调执行长度时，可以同时问两个问题。计划里的动作有多一致？上一段执行的结果有多可信？如果硬件能稳定提供夹爪读数和腕部图像，这两个答案可以直接用于决定下一次观察的时机。

### 下一步读哪里

对照 [S7](https://arxiv.org/html/2612.16123v1#S1.F2) [S14](https://arxiv.org/html/2612.16123v1#S3.SS3.p4.1) [S15](https://arxiv.org/html/2612.16123v1#S3.SS5.p2.1) 查失配分数怎样同时影响预算和下界，尤其是下界何时会阻止继续缩短。再用 [S20](https://arxiv.org/html/2612.16123v1#S4.T1.5.1) [S33](https://arxiv.org/html/2612.16123v1#S4.T4.5.1) 对照分任务结果，核查关闭交互反馈和匹配推理耗时的比较能否解释差异。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.16123v1
- 获取时间：2026-12-12T00:14:15.392999+00:00
- [S1] [How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies · 正文段落 1](https://arxiv.org/html/2612.16123v1#abstract1.1)
- [S2] [1 Introduction · 正文段落 2](https://arxiv.org/html/2612.16123v1#S1.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.16123v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.16123v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.16123v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.16123v1#S1.p4.2)
- [S7] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.16123v1#S1.F2)
- [S8] [2.1 VLA Models and Adaptive Action Chunking · 正文段落 11](https://arxiv.org/html/2612.16123v1#S2.SS1.p1.1)
- [S9] [2.2 Interaction Feedback and Execution State Modeling · 正文段落 13](https://arxiv.org/html/2612.16123v1#S2.SS2.p1.1)
- [S10] [3 Method · 正文段落 14](https://arxiv.org/html/2612.16123v1#S3.p1.1)
- [S11] [3.1 Action Generation and Stepwise Uncertainty · 正文段落 15](https://arxiv.org/html/2612.16123v1#S3.SS1.p1.1)
- [S12] [3.1 Action Generation and Stepwise Uncertainty · 正文段落 19](https://arxiv.org/html/2612.16123v1#S3.SS1.p3.2)
- [S13] [3.2 Channel Calibration and Event-Weighted Costs · 正文段落 22](https://arxiv.org/html/2612.16123v1#S3.SS2.p1.1)
- [S14] [3.3 Interaction Stage and Duration Inference · 正文段落 31](https://arxiv.org/html/2612.16123v1#S3.SS3.p4.1)
- [S15] [3.5 Online Execution and Statistical Calibration · 正文段落 43](https://arxiv.org/html/2612.16123v1#S3.SS5.p2.1)
- [S16] [4 Experiments · 正文段落 46](https://arxiv.org/html/2612.16123v1#S4.p1.1)
- [S17] [4.1.1 Benchmarks · 正文段落 47](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS1.Px1.p1.1)
- [S18] [4.1.2 Evaluation Details · 正文段落 50](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS2.p1.1)
- [S19] [4.1.3 Quantitative Results · 正文段落 52](https://arxiv.org/html/2612.16123v1#S4.T1)
- [S20] [4.1.3 Quantitative Results · 正文段落 53](https://arxiv.org/html/2612.16123v1#S4.T1.5.1)
- [S21] [4.1.3 Quantitative Results · 正文段落 57](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS3.Px1.p1.1)
- [S22] [4.1.3 Quantitative Results · 正文段落 58](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS3.Px2.p1.1)
- [S23] [4.1.3 Quantitative Results · 正文段落 59](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS3.Px3.p1.1)
- [S24] [4.1.3 Quantitative Results · 正文段落 60](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS3.Px4.p1.1)
- [S25] [4.1.4 Qualitative Results · 正文段落 61](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS4.Px1.p1.1)
- [S26] [4.1.4 Qualitative Results · 正文段落 63](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS4.Px3.p1.1)
- [S27] [4.1.5 Scalability and Efficiency · 正文段落 65](https://arxiv.org/html/2612.16123v1#S4.T2)
- [S28] [4.1.5 Scalability and Efficiency · 正文段落 66](https://arxiv.org/html/2612.16123v1#S4.T2.5.1)
- [S29] [4.1.5 Scalability and Efficiency · 正文段落 68](https://arxiv.org/html/2612.16123v1#S4.SS1.SSS5.Px1.p1.1)
- [S30] [4.2 Real Robot Experiments · 正文段落 70](https://arxiv.org/html/2612.16123v1#S4.T3)
- [S31] [4.2 Real Robot Experiments · 正文段落 71](https://arxiv.org/html/2612.16123v1#S4.T3.5.1)
- [S32] [4.2 Real Robot Experiments · 正文段落 72](https://arxiv.org/html/2612.16123v1#S4.T4)
- [S33] [4.2 Real Robot Experiments · 正文段落 73](https://arxiv.org/html/2612.16123v1#S4.T4.5.1)
- [S34] [4.2 Real Robot Experiments · 正文段落 74](https://arxiv.org/html/2612.16123v1#S4.F7)
- [S35] [4.2 Real Robot Experiments · 正文段落 75](https://arxiv.org/html/2612.16123v1#S4.F8)
- [S36] [4.2.1 Experimental Setup · 正文段落 76](https://arxiv.org/html/2612.16123v1#S4.SS2.SSS1.p1.1)
- [S37] [4.2.3 Results · 正文段落 78](https://arxiv.org/html/2612.16123v1#S4.SS2.SSS3.p1.1)
- [S38] [5 Conclusion · 正文段落 79](https://arxiv.org/html/2612.16123v1#S5.p1.1)
- [S39] [5 Conclusion · 正文段落 80](https://arxiv.org/html/2612.16123v1#S5.p2.1)
- [S40] [5 Conclusion · 正文段落 81](https://arxiv.org/html/2612.16123v1#S5.p3.1)
- [S41] [LLM Usage Statement · 正文段落 82](https://arxiv.org/html/2612.16123v1#Sx1.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/How Far Next Interaction-Guided Adaptive Action Chunking for Vision-Language-Act.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities. However, longer action chunks slow the model's response to new information, whereas shorter chunks are more prone to motion discontinuities due to mode switching. Therefore, selecting the optimal chunk length remains a major challenge. Existing methods based on empirically selected chunk lengths constrain the performance and scalability of VLA models across different manipulation tasks during inference. To address this issue, we propose Interaction-Guided Action Chunking (IGAC), an adaptive action chunking strategy. This strategy determines the initial execution horizon based on the degree of disagreement among candidate actions and uses gripper feedback and wrist-view visual observations to drive a hidden semi-Markov model that adaptively adjusts the execution horizon. Results across multiple simulation environments and real robots demonstrate that our method significantly outperforms existing state-of-the-art methods. The source code and pretrained models will be publicly released upon acceptance.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16123v1
- Authors: Ruoyu Wang, Mingyu Ma, Xintong Liu, Shengyao Zhou, Ying Wang, Rui Qian, Dawen Tian, Wenqi Ren
- Published: 2026-12-10T04:53:33Z
- Age days: 1

</details>
