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
url: "https://arxiv.org/abs/2612.06021"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-11
concepts: ["多模态基础模型", "智能体 Agent", "机器人学习", "具身智能评测与基准"]
---

# Fast-RUA: Post-Training a Real-Time Robot-Use Agent

> [!summary] 这篇论文到底做了什么（基于摘要）
> Fast-RUA 把相机几何和三维感知交给专用工具，让开源 Qwen 模型用更短的推理决定该调用什么、接下来做什么。作者先用简洁的专家轨迹微调，再在仿真中做强化学习。

## 问题

机器人使用智能体做多步操作时，可能反复估算物体位置、处理相机参数，再把判断写成长串推理。摘要指出，性能往往依赖专有前沿模型，推理延迟又可能让单项任务拖到数十分钟。部署上的具体瓶颈是每次决策都有等待成本，而长任务会累计许多次等待。

### 用一个例子理解

理解用例（非论文实验）：机器人要把积木放到盒子左侧。模型收到画面和指令，调用三维感知工具获得积木与盒子的位置，再根据输出决定先抓积木、随后移到盒子左侧。相机坐标的换算由工具处理，模型用返回的位置选择下一步操作。

## 创新点或方法

Fast-RUA 给模型接入专门的三维感知工具，把几何计算交给工具，模型负责选择调用和后续行动。训练时先用推理简洁的专家轨迹对 Qwen 做监督微调，再让它在仿真中执行任务并用强化学习更新。作者称工具和短轨迹缩短了训练回合。部署时模型产生工具调用，摘要未给出工具清单、奖励设计和底层控制接口。

### 方法如何工作

1. 给智能体接入三维感知工具，把需要反复处理的相机几何计算变成可调用的操作。
2. 用简短的专家轨迹做监督微调，让 Qwen 学习何时需要调用工具，以及如何从结果走到动作决策。
3. 在仿真中运行并做强化学习，让模型在任务回合里继续调整工具使用和行动选择。
4. 部署时根据当前任务发出工具调用，再用返回的信息推进操作。摘要只说明到这一分工，具体执行接口未交代。

### 必要术语

- 相机内参与外参：前者描述相机如何把三维点投到图像上，后者描述相机在空间中的位置和朝向；Fast-RUA 将涉及这些量的计算交给工具。
- 专家轨迹：示范智能体如何推理、调用工具和行动的记录；Fast-RUA 用简洁版本做监督微调。
- 零样本：直接在目标评测任务上运行；真机和 RoboLab 的报告都涉及从已有训练环境迁移到新设置。

## 证据

摘要报告，LIBERO 学习曲线在约 10 小时、30 次强化学习更新后达到 88.76% 成功率，高于 GPT-6 Astra 的 80.6% 参考值。在留出的 RoboLab 上，基础模型为 20.0%。成对零样本对照中，监督微调后的 42.1% 经 LIBERO 强化学习升至 50.8%。摘要还报告工具调用可在 1 秒内发出，以及真机长程任务可零样本实时运行，未给真机成功率、端到端耗时或工具执行时间。

## 局限

RoboLab 的成对结果支持在该测评设置下，加入 LIBERO 强化学习后成功率更高。要判断工具和短推理各自节省了多久，需要拆开比较。摘要中的亚秒数字对应发出工具调用，真机部署还要计入工具返回、决策频率和实际动作耗时。

- **判断**：值得细读专家轨迹与延迟测量，因为复用这套方法需要知道短推理保留了哪些决策，以及一整轮操作究竟省了多少时间。

## 研究关联

遇到反复出现、可按固定输入输出求解的空间计算，可以把它变成工具，再训练模型学会何时用、如何接结果。这同时减少部署时的生成负担和强化学习采样时反复生成的文本。

### 下一步读哪里

先看一条专家轨迹和一轮真实调用，核查工具输入、返回值与动作接口。再确认 LIBERO 参考值是否同协议，RoboLab 成对比较共享哪些任务，以及延迟统计是否覆盖工具执行和机器人运动。

- **概念**：多模态基础模型 智能体 Agent 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/Fast-RUA Post-Training a Real-Time Robot-Use Agent.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.06021v3 Announce Type: replace Abstract: Robot-use agents (RUAs) have demonstrated strong capabilities in robotic manipulation, yet two major barriers hinder their practical deployment: strong performance often relies on frontier proprietary models, and high inference latency can stretch the completion time of a single task to tens of minutes. As an initial effort toward locally deployable, real-time robot-use agents, we introduce Fast-RUA, an agent based on an open-source model. Our approach makes two key design choices. First, we observe that frontier models often perform extensive spatial reasoning and computation, including calculations involving camera intrinsics, extrinsics, and geometric relationships. We enable the model to directly invoke dedicated 3D perception tools to reduce this burden. Second, while reasoning is critical for strong performance, lengthy reasoning traces introduce substantial latency. We train a Qwen model to reason concisely through supervised fine-tuning (SFT) on expert traces with concise reasoning, followed by reinforcement learning (RL) in simulated environments. Together, the tool harness and concise expert traces shorten rollouts, accelerating RL training, and enable the agent to make tool calls in less than one second. On LIBERO, the Fast-RUA learning curve reaches 88.76\% after 30 RL updates in about 10 hours, above GPT-6 Astra's 80.6\% reference. On the held-out RoboLab benchmark, the base model achieves 20.0\%, and LIBERO RL improves paired zero-shot success from 42.1\% after SFT to 50.8\%. Fast-RUA also operates zero-shot in real time on long-horizon, real-world tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06021
- Authors: Yanjiang Guo, Haodong Yan, Zhide Zhong, Tun Ban, Jingyue Gao, Xiang Ji, Chenxin Liu, Yichen Liu, Qingzhou Lu, Yibo Ma, Chengming Shi, Qingyuan Yang, Puzhen Yuan, Shunkai Zhou, Xiang Zhu, Haoang Li, Jianyu Chen
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
