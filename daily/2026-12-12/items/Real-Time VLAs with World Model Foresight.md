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
url: "https://arxiv.org/abs/2612.17132v1"
published: "2026-12-10T17:13:33Z"
age_days: 1
score: 35
created: 2026-12-12
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA"]
---

# Real-Time VLAs with World Model Foresight

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> WM4VLA 在机械臂执行上一段动作时，预测下一段接手那一刻的画面，再让 VLA 据此规划。它只生成目标时刻的画面，尽量缩短预测本身带来的额外等待。

## 问题

异步控制让机器人边动边算下一段，但开始推理时拍到的画面会逐渐过时。即使新旧动作接得顺、机械臂状态也推到了交接时刻，移动目标仍可能已经离开画面中的旧位置。加一个预测模型又会占用时间，画面必须再往未来多预测一截。[S1](https://arxiv.org/html/2612.17132v1#abstract1.1) [S5](https://arxiv.org/html/2612.17132v1#S1.p2.1) [S9](https://arxiv.org/html/2612.17132v1#S2.SS0.SSS0.Px1.p1.1)

### 用一个例子理解

理解用例（非论文实验）｜输入是传送带上工件的当前图像、夹取指令、即将执行的旧动作和交接时间。预测器生成交接时工件和机械臂的位置画面，VLA 据此输出对准预测落点的新抓取动作块，在旧动作结束时接手。

## 创新点或方法

调度器从下一段动作的开始时刻往回排，把世界模型和 VLA 的串行延迟都计入预测跨度。旧动作继续执行，世界模型读取源图像、已承诺执行的动作和目标跨度，直接生成交接时刻的观测。VLA 随后用预测画面规划下一段。世界模型训练时用专家动作连接源帧和目标帧，再蒸馏成少步去噪模型。WM4VLA 冻结 VLA，WM4VLA+ 则用部署时同一预测器生成的画面做后训练，机器人状态和专家动作仍取目标时刻的数据。[S14](https://arxiv.org/html/2612.17132v1#S4.SS1.p1.1) [S15](https://arxiv.org/html/2612.17132v1#S4.SS2.p1.1) [S16](https://arxiv.org/html/2612.17132v1#S4.SS2.SSS0.Px1.p1.2) [S17](https://arxiv.org/html/2612.17132v1#S4.SS2.SSS0.Px3.p1.4) [S18](https://arxiv.org/html/2612.17132v1#S4.SS3.SSS0.Px1.p1.1) [S19](https://arxiv.org/html/2612.17132v1#S4.SS3.SSS0.Px2.p1.1) [S20](https://arxiv.org/html/2612.17132v1#S4.SS4.p1.1) [S21](https://arxiv.org/html/2612.17132v1#S4.SS4.p2.1)

### 方法如何工作

1. 由预测器延迟、策略延迟和控制周期算出交接时刻，让旧动作在这段时间持续执行。
2. 把当前图像、已承诺动作和交接跨度交给世界模型，只预测终点画面，减少逐帧滚动的开销与误差。
3. 用终点画面及对齐的机器人状态规划下一段动作，在交接时让新动作接手。
4. 若使用 WM4VLA+，提前用同一预测器生成训练画面，保留目标时刻的专家动作监督，让策略熟悉部署时的输入。

### 必要术语

- 动作条件世界模型：给定当前画面和接下来会执行的动作来预测变化；这里直接预报指定交接时刻。
- 已承诺动作：新计划计算期间机器人会继续执行的动作；它们既填补等待时间，也为未来画面预测提供条件。

## 证据

Kinetix 仿真中，同一冻结策略在 VLA 延迟 8 步、世界模型延迟 1 步时，求解率为 68.3%，朴素异步约 36%。Meta-World MT50 固定策略和调度、只换输入画面的对照中，旧帧、预测帧和真实未来帧的平均成功率分别为 47.56%、55.91%、60.53%。[S32](https://arxiv.org/html/2612.17132v1#S5.SS2.SSSx1.p1.1) [S39](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px1.p1.1) Franka 传送带抓取每方法 50 次，WM4VLA 成功 31 次、RTC 成功 26 次，成功试验平均用时分别为 18.04 秒和 19.72 秒。[S30](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px3.p1.1) [S35](https://arxiv.org/html/2612.17132v1#S5.T3.1) [S36](https://arxiv.org/html/2612.17132v1#S5.T3) 单张 RTX 4090 上，世界模型延迟从 4.18 秒降至 31.3 毫秒，VLA 延迟另测为 63.7 毫秒。[S1](https://arxiv.org/html/2612.17132v1#abstract1.1) [S29](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px2.p1.1)

## 局限

作者指出跨度越长越难预测，VLA 后训练也会让部分难度组下滑。[S40](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px2.p1.1) [S41](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px3.p1.1) 仿真换帧对照隔离了观测输入的效果，真机结果来自一项传送带任务。我会核查延迟抖动、目标突然变速或遮挡时，预测画面的误差会怎样传给动作。

- **判断**：值得细读调度、世界模型加速和换帧消融。这个方案的取舍在于，预测得更准带来的收益能否覆盖预测增加的时延。

## 研究关联

如果物体在推理期间会明显移动，可以把动作实际开始的时刻当作视觉输入的时间基准。仿真中换成真实未来帧的对照也提供了一种诊断办法，用来估计视觉时差还有多少改进空间。

### 下一步读哪里

先用 [S14](https://arxiv.org/html/2612.17132v1#S4.SS1.p1.1) [S28](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px1.p1.1) [S29](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px2.p1.1) [S30](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px3.p1.1) 检查总延迟如何换成控制步数，以及推理错过交接时间时的处理。再读 [S39](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px1.p1.1) [S40](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px2.p1.1) 的两组对照，分别判断预测画面和 VLA 后训练的收益，并核查延迟统计是否覆盖完整在线流程。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA
- **筛选分数**：35
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.17132v1
- 获取时间：2026-12-12T00:14:18.358321+00:00
- [S1] [Real-Time VLAs with World Model Foresight · 正文段落 1](https://arxiv.org/html/2612.17132v1#abstract1.1)
- [S2] [Real-Time VLAs with World Model Foresight · 正文段落 2](https://arxiv.org/html/2612.17132v1#p1.1)
- [S3] [Real-Time VLAs with World Model Foresight · 正文段落 3](https://arxiv.org/html/2612.17132v1#p1.2)
- [S4] [Real-Time VLAs with World Model Foresight · 正文段落 4](https://arxiv.org/html/2612.17132v1#p1.3)
- [S5] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.17132v1#S1.p2.1)
- [S6] [1 Introduction · 正文段落 14](https://arxiv.org/html/2612.17132v1#S1.p6.1)
- [S7] [1 Introduction · 正文段落 17](https://arxiv.org/html/2612.17132v1#S1.I1.i2)
- [S8] [1 Introduction · 正文段落 18](https://arxiv.org/html/2612.17132v1#S1.I1.i3)
- [S9] [2 Related Work · 正文段落 19](https://arxiv.org/html/2612.17132v1#S2.SS0.SSS0.Px1.p1.1)
- [S10] [2 Related Work · 正文段落 20](https://arxiv.org/html/2612.17132v1#S2.SS0.SSS0.Px2.p1.1)
- [S11] [3 Preliminaries · 正文段落 21](https://arxiv.org/html/2612.17132v1#S3.SS0.SSS0.Px1.p1.1)
- [S12] [3 Preliminaries · 正文段落 23](https://arxiv.org/html/2612.17132v1#S3.SS0.SSS0.Px1.p1.2)
- [S13] [4 Method · 正文段落 27](https://arxiv.org/html/2612.17132v1#S4.p1.1)
- [S14] [4.1 Execution-Aligned Scheduling Pipeline · 正文段落 29](https://arxiv.org/html/2612.17132v1#S4.SS1.p1.1)
- [S15] [4.2 Horizon-Conditioned World Model · 正文段落 36](https://arxiv.org/html/2612.17132v1#S4.SS2.p1.1)
- [S16] [4.2 Horizon-Conditioned World Model · 正文段落 40](https://arxiv.org/html/2612.17132v1#S4.SS2.SSS0.Px1.p1.2)
- [S17] [4.2 Horizon-Conditioned World Model · 正文段落 53](https://arxiv.org/html/2612.17132v1#S4.SS2.SSS0.Px3.p1.4)
- [S18] [4.3 End-to-End Acceleration Scheme · 正文段落 55](https://arxiv.org/html/2612.17132v1#S4.SS3.SSS0.Px1.p1.1)
- [S19] [4.3 End-to-End Acceleration Scheme · 正文段落 56](https://arxiv.org/html/2612.17132v1#S4.SS3.SSS0.Px2.p1.1)
- [S20] [4.4 Foresight-Aware VLA Adaptation · 正文段落 61](https://arxiv.org/html/2612.17132v1#S4.SS4.p1.1)
- [S21] [4.4 Foresight-Aware VLA Adaptation · 正文段落 62](https://arxiv.org/html/2612.17132v1#S4.SS4.p2.1)
- [S22] [4.4 Foresight-Aware VLA Adaptation · 正文段落 65](https://arxiv.org/html/2612.17132v1#S4.F4)
- [S23] [5 Experiments · 正文段落 66](https://arxiv.org/html/2612.17132v1#S5.p1.1)
- [S24] [5 Experiments · 正文段落 67](https://arxiv.org/html/2612.17132v1#S5.T1.1)
- [S25] [5 Experiments · 正文段落 68](https://arxiv.org/html/2612.17132v1#S5.T1)
- [S26] [5 Experiments · 正文段落 69](https://arxiv.org/html/2612.17132v1#S5.T2.1)
- [S27] [5 Experiments · 正文段落 70](https://arxiv.org/html/2612.17132v1#S5.T2)
- [S28] [5.1 Experimental Setup · 正文段落 71](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px1.p1.1)
- [S29] [5.1 Experimental Setup · 正文段落 72](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px2.p1.1)
- [S30] [5.1 Experimental Setup · 正文段落 73](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px3.p1.1)
- [S31] [5.1 Experimental Setup · 正文段落 74](https://arxiv.org/html/2612.17132v1#S5.SS1.SSS0.Px4.p1.1)
- [S32] [Kinetix · 正文段落 75](https://arxiv.org/html/2612.17132v1#S5.SS2.SSSx1.p1.1)
- [S33] [Real-World Evaluation · 正文段落 78](https://arxiv.org/html/2612.17132v1#S5.F5)
- [S34] [Real-World Evaluation · 正文段落 79](https://arxiv.org/html/2612.17132v1#S5.F6)
- [S35] [Real-World Evaluation · 正文段落 80](https://arxiv.org/html/2612.17132v1#S5.T3.1)
- [S36] [Real-World Evaluation · 正文段落 81](https://arxiv.org/html/2612.17132v1#S5.T3)
- [S37] [Real-World Evaluation · 正文段落 82](https://arxiv.org/html/2612.17132v1#S5.SS2.SSSx3.p1.1)
- [S38] [Real-World Evaluation · 正文段落 83](https://arxiv.org/html/2612.17132v1#S5.SS2.SSSx3.p2.1)
- [S39] [5.3 Ablation Studies · 正文段落 84](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px1.p1.1)
- [S40] [5.3 Ablation Studies · 正文段落 85](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px2.p1.1)
- [S41] [5.3 Ablation Studies · 正文段落 86](https://arxiv.org/html/2612.17132v1#S5.SS3.SSS0.Px3.p1.1)
- [S42] [Appendix E Meta-World Training Pipeline · 正文段落 199](https://arxiv.org/html/2612.17132v1#A5.SS0.SSS0.Px1.p1.1)
- [S43] [Appendix E Meta-World Training Pipeline · 正文段落 200](https://arxiv.org/html/2612.17132v1#A5.T18.1)
- [S44] [Appendix E Meta-World Training Pipeline · 正文段落 201](https://arxiv.org/html/2612.17132v1#A5.T18)
- [S45] [E.1 LightVAE Distillation · 正文段落 202](https://arxiv.org/html/2612.17132v1#A5.SS1.SSS0.Px1.p1.1)
- [S46] [E.1 LightVAE Distillation · 正文段落 207](https://arxiv.org/html/2612.17132v1#A5.SS1.SSS0.Px2.p1.1)
- [S47] [E.1 LightVAE Distillation · 正文段落 208](https://arxiv.org/html/2612.17132v1#A5.SS1.SSS0.Px3.p1.1)
- [S48] [E.1 LightVAE Distillation · 正文段落 213](https://arxiv.org/html/2612.17132v1#A5.T19.1)
- [S49] [E.2 Horizon-Conditioned Teacher Training · 正文段落 215](https://arxiv.org/html/2612.17132v1#A5.SS2.SSS0.Px1.p1.1)
- [S50] [E.2 Horizon-Conditioned Teacher Training · 正文段落 216](https://arxiv.org/html/2612.17132v1#A5.E27)
- [S51] [E.2 Horizon-Conditioned Teacher Training · 正文段落 217](https://arxiv.org/html/2612.17132v1#A5.SS2.SSS0.Px1.p1.2)
- [S52] [E.2 Horizon-Conditioned Teacher Training · 正文段落 218](https://arxiv.org/html/2612.17132v1#A5.SS2.SSS0.Px2.p1.1)
- [S53] [E.2 Horizon-Conditioned Teacher Training · 正文段落 219](https://arxiv.org/html/2612.17132v1#A5.SS2.SSS0.Px3.p1.1)
- [S54] [E.2 Horizon-Conditioned Teacher Training · 正文段落 220](https://arxiv.org/html/2612.17132v1#A5.SS2.SSS0.Px3.p2.1)
- [S55] [E.2 Horizon-Conditioned Teacher Training · 正文段落 221](https://arxiv.org/html/2612.17132v1#A5.E28)
- [S56] [E.2 Horizon-Conditioned Teacher Training · 正文段落 222](https://arxiv.org/html/2612.17132v1#A5.SS2.SSS0.Px3.p2.2)
- [S57] [E.2 Horizon-Conditioned Teacher Training · 正文段落 225](https://arxiv.org/html/2612.17132v1#A5.T20)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/Real-Time VLAs with World Model Foresight.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the execution-time observation. WM4VLA follows an execution-aligned schedule that coordinates ongoing robot execution with sequential world-model forecasting and VLA inference. As the robot executes committed actions, the world model first forecasts the execution-time observation, and the VLA then plans the next chunk from that forecast. Because forecasting precedes VLA inference, every millisecond of world-model latency extends the required forecast horizon, tightly coupling forecasting accuracy and speed. WM4VLA addresses this coupling through two key designs, namely a horizon-conditioned world model that learns action-conditioned dynamics and directly forecasts the observation at the scheduled horizon without generating intermediate frames, and an end-to-end acceleration scheme that reduces latency from 4.18 s to 31.3 ms on a single consumer-grade NVIDIA RTX 4090 GPU. To evaluate WM4VLA, we conduct challenging experiments in simulation on Kinetix and Meta-World, and on a real-world dynamic conveyor-picking task. Our method outperforms real-time asynchronous VLA baselines both without and with policy retraining, demonstrating the feasibility of world-model foresight for high-fidelity real-time control.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17132v1
- Authors: Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang, Yuan Meng, Zhi Wang
- Published: 2026-12-10T17:13:33Z
- Age days: 1

</details>
