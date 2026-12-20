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
url: "https://arxiv.org/abs/2612.29342v1"
published: "2026-12-17T18:34:37Z"
age_days: 2
score: 30
created: 2026-12-20
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA"]
---

# SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> SwiftWAM 让机器人一边执行动作，一边更新对未来的预测。它把近期计划排得密、远期计划排得疏，每轮只更新一次，再把眼前要做的部分转换成动作，从而降低闭环控制延迟。

## 问题

机器人既要考虑接下来几秒怎样完成任务，又要根据眼前变化及时纠偏。大型预训练视频或视觉语言模型每次预测耗时较长，在消费级显卡上很难高频更新控制。即便远期计划仍有参考价值，每轮重新花大量计算把它预测得很细，也会挤占当前决策的时间。

### 用一个例子理解

理解用例（非论文实验）：机器人接到“把毛巾放进抽屉”的指令。它细致预测接近把手的近期过程，粗略保留拉开抽屉和放入毛巾的远期计划。把手位置发生变化后，下一轮更新近期预测，再生成修正后的手臂动作。

## 创新点或方法

SwiftWAM 使用冻结的小型视觉特征，从头训练一个在特征空间预测未来的流匹配世界模型。它为近期安排较密的预测时刻，为远期安排较稀的时刻。推理时沿时间滚动更新这些预测，每轮只做一步去噪，再把近期计划交给一个不直接读取语言的逆动力学模型生成动作。这样，远期预测可以随控制循环继续更新。模型还支持整段任务记忆，并有低延迟异步版本。具体训练损失和异步调度方式，摘要未说明。

### 方法如何工作

1. 把当前画面转换为紧凑的视觉特征，减少预测未来时需要处理的信息量。
2. 为不同远近的未来时刻分配疏密不同的预测位置，同时保存近期细节和远期方向。
3. 每个控制周期只做一步滚动去噪，让尚未执行的计划有机会在后续周期继续修正。
4. 截取近期计划，由逆动力学模型转换成机器人动作，使执行模块专注于眼前的状态变化。
5. 获得新观测后继续滚动更新，需要记住早期线索时可利用整段任务历史。

### 必要术语

- 潜在空间：用压缩后的特征表示场景；本文在这里预测未来，减少处理完整图像的负担。
- 多时间跨度预测：同时预测距离当前远近不同的未来状态；本文对近期和远期采用不同密度。
- 逆动力学模型（IDM）：根据当前状态和希望达到的状态推断该做什么动作；本文用它执行近期计划。
- 闭环频率：每秒根据反馈更新控制的次数；用于衡量机器人可以多快地纠偏。

## 证据

摘要报告，SwiftWAM 在 RoboTwin 2.0 C2R 的干净、二维增强和同轨迹三维重渲染协议下均超过匹配的从头训练基线，平均成功率达到 78.7%。在 LIBERO 系列中，0.85B 版本未经改写增强，在自然语言改写测试达到 80.7%，异步版本在 LIBERO-Para 达到 97.1%。在 MIKASA-Robo-VLA 隐藏线索任务中，使用完整历史的 55M 世界模型版本达到 66.4%，记忆增强的 MME-VLA 为 21.0%。另一个 0.63B 异步版本在单张 RTX 4090 上实现 15～30 Hz 闭环控制。

## 局限

摘要中的准确率、记忆表现和运行频率来自不同版本，不能合并成同一个模型的能力。部署演示也没有给出对应的真机成功率。还需要核查滚动预测、模型规模和异步执行各自贡献了多少加速。

- **判断**：值得精读滚动预测和异步执行的实现，尤其要看模型如何在新观测到来时修正已经启动的远期计划。

## 研究关联

规划未来时，各个时刻不必拥有同样的精度。只要能根据新观测持续修正，就可以把更多计算留给马上要执行的动作。这个思路尤其适合既要保留较长计划，又需要及时纠偏的控制任务。

### 下一步读哪里

先核查各预测时刻怎样滚动、怎样加入最新观测，再看逆动力学模型接收什么信息。最后检查 15～30 Hz 的测量范围、异步计划滞后程度，以及不同模型版本对应的测试条件。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA
- **筛选分数**：30
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/SwiftWAM Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively supporting feature canonicalization and full-episode memory. On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data). Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B Fast-WAM across visual perturbation, relayout, and paraphrase suites, and reaches 97.1% on LIBERO-Para with SwiftWAM-Async. With full-episode history, a 55M-WM SwiftWAM reaches 66.4% on MIKASA-Robo-VLA hidden-cue tasks, outperforming the memory-augmented MME-VLA baseline (21.0%). Deployed on a single RTX 4090, a 0.63B SwiftWAM-Async runs closed-loop at 15-30 Hz, smoothly completing long-horizon manipulation tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.29342v1
- Authors: Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou
- Published: 2026-12-17T18:34:37Z
- Age days: 2

</details>
