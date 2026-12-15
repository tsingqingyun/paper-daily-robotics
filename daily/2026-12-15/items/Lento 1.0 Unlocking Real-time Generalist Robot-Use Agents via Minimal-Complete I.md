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
url: "https://arxiv.org/abs/2612.18627v1"
published: "2026-12-11T14:56:37Z"
age_days: 3
score: 40
created: 2026-12-15
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Lento 1.0 发现，让视觉语言模型控制机器人时，给它太多编程自由反而可能更难学。它用 Min ARI 保留定位、移动、抓取和反馈纠错所需的动作，把输出统一成短代码，让模型集中学习该对什么物体做什么。

## 问题

大模型能理解复杂指令，但远程调用、长段推理代码和不断累积的图像历史让机器人等得太久。较小的开放权重模型跑得快，却容易找错目标、算错相对移动量或在失败后继续执行。自由编程还允许同一个动作有大量等价写法，有限的示范被分散到这些写法上。[S3](https://arxiv.org/html/2612.18627v1#S1.p1.1) [S4](https://arxiv.org/html/2612.18627v1#S1.F2) [S5](https://arxiv.org/html/2612.18627v1#S1.p2.1)

### 用一个例子理解

理解用例（非论文实验）：输入“把黄色胶带放进抽屉”和当前图像。模型查询黄色胶带的位置，移动夹爪并闭合。下一轮发现胶带仍在桌上，就重新定位并调整抓取高度，确认拿起后再移动到抽屉上方释放。

## 创新点或方法

作者逐步改变机器人接口的表达能力。接口太简单，模型无法定位或纠错。功能足够后，继续增加重复工具，主要增加了模型需要学习的代码变化。最终保留五个核心操作，并为移动和双臂补充扩展。训练用6,584条纯仿真闭环轨迹，保留失败后的恢复过程，冻结视觉编码器，仅监督当前短代码的生成。推理时读取最新图像、语义地图和执行回执，用自然语言指定目标，由 MolmoPoint 找位置，再输出规范动作。RUAInfer 负责加速推理和运动中的监测。[S7](https://arxiv.org/html/2612.18627v1#S1.p4.1)[S9](https://arxiv.org/html/2612.18627v1#S1.I1.i2)[S12](https://arxiv.org/html/2612.18627v1#S4.SS2.p1.1)[S21](https://arxiv.org/html/2612.18627v1#S8.T8.5.1)

### 方法如何工作

1. 把指令和最新画面转成目标描述，通过定位工具获得操作位置，减少模型直接猜像素的负担。
2. 根据目标位置选择规范的移动或夹爪操作，让同一种物理行为拥有稳定的代码表达。
3. 执行后读取新画面和回执，判断动作是否达到预期，必要时重新定位或修正相对位移。
4. 训练时保留这些纠错过程，让模型从失败后的观测中学会下一步该怎么办。
5. 部署时复用已有上下文并让监测与运动重叠，减少相邻动作之间的等待。

### 必要术语

- ARI：模型能调用的机器人动作以及能收到的反馈；决定模型有哪些办法完成任务。
- Min ARI：保留必要功能、尽量减少重复表达的接口；降低有限示范下的学习难度。
- 闭环监督：训练样本包含执行结果以及看到结果后的下一步决策；让模型学习恢复行为。
- 语义定位：先说出需要操作的对象，再由视觉工具找出位置；分开处理目标选择和坐标估计。

## 证据

仅用匹配的 LIBERO 数据训练，在 LIBERO、LIBERO-Pro、RoboLab、VLABench 上，Qwen 自由编程的平均成功率为24.45%，换成 Min ARI 后为51.00%。直接预测像素为29.46%，离线拼装动作训练为14.08%。这些是受控消融，不能当成完整模型成绩。[S15](https://arxiv.org/html/2612.18627v1#S4.T4) [S16](https://arxiv.org/html/2612.18627v1#S4.T4.5.1) [S17](https://arxiv.org/html/2612.18627v1#S4.SS3.p1.1) [S18](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px1.p1.1) [S19](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px2.p1.1)[S22](https://arxiv.org/html/2612.18627v1#S11.p1.1) 完整模型还测试了三种真机。静态 Franka 任务在8张 H100 上扣除网络耗时后端到端延迟为0.89秒。[S21](https://arxiv.org/html/2612.18627v1#S8.T8.5.1)

## 局限

作者明确限定了平行夹爪、运动学控制和稳定网络等适用条件，灵巧手、力敏感装配和精细接触仍待解决。[S21](https://arxiv.org/html/2612.18627v1#S8.T8.5.1) 此外，接口简化在 VLABench 的这组消融中并未提高成绩，平均收益不能直接推广到每个环境。

- **判断**：今天最值得优先精读的一篇，重点看表4，因为它把定位方式、动作表达和闭环数据的作用拆开验证了。

## 研究关联

如果模型经常知道该抓什么，却写出错误调用，值得先把等价动作统一成一种表达，并让训练数据包含真实的失败和恢复，再考虑扩大模型。这里的受控实验说明，接口本身就能显著改变有限数据的学习效果。

### 下一步读哪里

先对照 [S16](https://arxiv.org/html/2612.18627v1#S4.T4.5.1)[S22](https://arxiv.org/html/2612.18627v1#S11.p1.1) 检查自由编程基线控制了哪些变量，再读 [S19](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px2.p1.1) 看多来源训练为什么对 VLABench 特别重要。部署前应核查 [S21](https://arxiv.org/html/2612.18627v1#S8.T8.5.1) 中的硬件配置、网络延迟和运动监测耗时。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.18627v1
- 获取时间：2026-12-15T00:13:38.592499+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2612.18627v1#p1.2)
- [S2] [Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces · 正文段落 2](https://arxiv.org/html/2612.18627v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.18627v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.18627v1#S1.F2)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.18627v1#S1.p2.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.18627v1#S1.p3.1)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.18627v1#S1.p4.1)
- [S8] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.18627v1#S1.p5.1)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.18627v1#S1.I1.i2)
- [S10] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.18627v1#S1.I1.i4)
- [S11] [4 Training Lento 1.0: Pure-Simulation Closed-Loop Trajectory SFT · 正文段落 56](https://arxiv.org/html/2612.18627v1#S4.p1.1)
- [S12] [4.2 Direct CoT-Free Training Objective and Recipe · 正文段落 63](https://arxiv.org/html/2612.18627v1#S4.SS2.p1.1)
- [S13] [4.2 Direct CoT-Free Training Objective and Recipe · 正文段落 64](https://arxiv.org/html/2612.18627v1#S4.E3)
- [S14] [4.2 Direct CoT-Free Training Objective and Recipe · 正文段落 65](https://arxiv.org/html/2612.18627v1#S4.SS2.p1.2)
- [S15] [4.3 Controlled Training Ablations · 正文段落 66](https://arxiv.org/html/2612.18627v1#S4.T4)
- [S16] [4.3 Controlled Training Ablations · 正文段落 67](https://arxiv.org/html/2612.18627v1#S4.T4.5.1)
- [S17] [4.3 Controlled Training Ablations · 正文段落 68](https://arxiv.org/html/2612.18627v1#S4.SS3.p1.1)
- [S18] [4.3 Controlled Training Ablations · 正文段落 69](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px1.p1.1)
- [S19] [4.3 Controlled Training Ablations · 正文段落 70](https://arxiv.org/html/2612.18627v1#S4.SS3.SSS0.Px2.p1.1)
- [S20] [6 Limitations and Future Outlook · 正文段落 99](https://arxiv.org/html/2612.18627v1#S6.p1.1)
- [S21] [8 Lento 1.0 Model and System Card · 正文段落 109](https://arxiv.org/html/2612.18627v1#S8.T8.5.1)
- [S22] [11 Training Hyperparameters, Optimization Recipe, and Distributed Infrastructure · 正文段落 138](https://arxiv.org/html/2612.18627v1#S11.p1.1)
- [S23] [11 Training Hyperparameters, Optimization Recipe, and Distributed Infrastructure · 正文段落 139](https://arxiv.org/html/2612.18627v1#S11.T11)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Lento 1.0 Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete I.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot-use agents (RUAs) built on large proprietary vision-language models (VLMs) generalize beyond specialist visuomotor policies, yet remain too slow for real-time control due to remote APIs, verbose chain-of-thought (CoT) code, and growing visual histories. Compact open-weight VLMs run far faster but lag sharply on manipulation, while direct training over unconstrained coding obscures what drives generalist control. We study the action-and-feedback layer between a VLM and robot hardware, termed the Agent-Robot Interface (ARI), and uncover a bias-variance trade-off. Missing primitives or closed-loop feedback cause approximation bias, whereas redundant APIs and unconstrained coding inflate finite-data learning variance. Balancing both reveals an inverted-U effect of ARIs favoring a Minimal-Complete ARI (Min ARI) regime near expressivity saturation. Within this regime, manipulation reduces to core primitives governed by semantic-spatial grounding, 3D relative motion, and closed-loop self-correction, enabling zero-shot transfer to unseen benchmarks and physical robots. Guided by these findings, we introduce Lento 1.0, an open-weight RUA built on Qwen3.8-27B at a concrete Min ARI via pure-simulation closed-loop SFT on 6.6k trajectories without RL or real-robot data. Lento internalizes all three capabilities without explicit CoT over compact structured inputs and outputs. At runtime, RUAInfer combines cloud and cloud-edge acceleration to cut turn-to-turn latency. Across eight simulation benchmarks spanning four seen and six unseen splits, six general multimodal benchmarks, and three physical robots covering cluttered manipulation, disturbance recovery, and unseen tasks such as Sudoku, Lento outperforms open-weight RUAs and approaches GPT-6 Astra while preserving general knowledge, achieving 0.89s network-excluded real-world end-to-end latency, over 10x faster than GPT-6 Astra.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18627v1
- Authors: Yixian Zhang, Yi Nie, Zuojun Li, Huanming Zhang, Jing Wei, Zhipeng Hu, Wenbo Li, Jiakai Zhou, Ke Cheng, Xu Fu, Zhijun Chen, Chunyang Zhu, Xin Xu, Jiaji Rao, Xi Luo, Lei Ke, Wenhao Tang, Qiuyi Gu, Xu Chen, Rui Ao, Kangyu Li, Minhang Huang, Chao Chen, Yuzhuo Miao, Jialin Zhang, Baodong Wu, Quanlu Zhang, Boxun Li, Wenbo Ding, Yu Wang, Feng Gao, Chao Yu
- Published: 2026-12-11T14:56:37Z
- Age days: 3

</details>
