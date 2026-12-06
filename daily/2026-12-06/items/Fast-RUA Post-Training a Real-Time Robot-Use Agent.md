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
url: "https://arxiv.org/abs/2612.06021v1"
published: "2026-12-03T16:30:21Z"
age_days: 2
score: 35
created: 2026-12-06
concepts: ["多模态基础模型", "智能体 Agent", "机器人学习", "具身智能评测与基准"]
---

# Fast-RUA: Post-Training a Real-Time Robot-Use Agent

> [!summary] 这篇论文到底做了什么（基于摘要）
> Fast-RUA 把相机和空间几何计算交给专用 3D 工具，并训练 Qwen 用更短的推理发起调用。它针对两项部署成本，即对闭源大模型的依赖和每一步决策的等待时间。

## 问题

机器人使用智能体往往靠强大的闭源模型来决定看哪里、怎么动。模型在推理中处理相机参数、坐标变换和物体几何关系，再生成长推理，任务可能拖到几十分钟。换成开放模型之后，还得让它在复杂操作里维持足够的成功率。

### 用一个例子理解

理解用例（非论文实验）：指令是把台面上的杯子放到托盘里。模型调用 3D 工具查询杯子和托盘的位置，拿到结果后选抓取和放置动作。放置后再看一眼，根据反馈决定结束还是调整。

## 创新点或方法

给模型提供专用 3D 感知工具，让它把几何计算交出去，把推理集中在下一步决策上。训练先用简短的专家轨迹做监督微调，再在仿真环境中用强化学习练习连续决策。作者报告工具和简短轨迹缩短了训练时的交互过程。部署时运行训练后的模型与工具，摘要未列出工具接口和奖励细节。

### 方法如何工作

1. 把相机几何和空间定位交给专用工具，给模型提供可直接用于动作判断的结果。
2. 用简短专家轨迹监督微调开放 Qwen 模型，让它练习用较少推理完成决策与调用。
3. 在仿真里用强化学习继续训练连续决策，再用训练后的模型和工具执行任务。

### 必要术语

- 相机内参与外参：前者描述相机怎样成像，后者描述相机相对作业空间的位置和朝向；本文把相关几何计算交给工具。
- 监督微调：模仿已给出的示例；本文用它让模型学习专家如何简洁地推理和调用工具。
- 零样本：直接在目标测试条件下尝试；本文用它考察经训练的策略在留出评测和真机任务中的迁移。

## 证据

摘要报告，LIBERO 仿真中约 10 小时、30 次强化学习更新后达到 88.76% 成功率，高于 GPT-6 Astra 的 80.6% 参考值。留出的 RoboLab 基础模型为 20.0%，配对零样本比较中，监督微调后的 42.1% 经 LIBERO 强化学习升到 50.8%。摘要还报告能在不到 1 秒内发起工具调用，并给出零样本实时真机长程任务结果的定性描述，未列真机任务数、成功率或端到端耗时。

## 局限

作者把这项工作定位为本地实时部署的初步尝试。亚秒级发起调用与机器人完成动作之间还隔着工具执行和控制。我会核查 GPT-6 Astra 参考值的工具与调用预算是否可比，以及真机速度的统计口径。

- **判断**：值得读到工具接口、训练消融和延迟定义，才能判断这种提速办法能否迁移到不同硬件和任务。

## 研究关联

如果智能体反复在文本里做同一种空间计算，可以把计算接口固定下来，再让模型学习何时调用、怎样根据返回值选动作。这样可以单独测量工具是否算对、模型是否用对，以及各自耗时。

### 下一步读哪里

先查一次调用的计时从何处开始、到何处结束。再比较只加工具、只改专家轨迹和继续做强化学习各自带来的变化，并核查 RoboLab 配对样本与真机评测的协议。

- **概念**：多模态基础模型 智能体 Agent 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Fast-RUA Post-Training a Real-Time Robot-Use Agent.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot-use agents (RUAs) have demonstrated strong capabilities in robotic manipulation, yet two major barriers hinder their practical deployment: strong performance often relies on frontier proprietary models, and high inference latency can stretch the completion time of a single task to tens of minutes. As an initial effort toward locally deployable, real-time robot-use agents, we introduce Fast-RUA, an agent based on an open-source model. Our approach makes two key design choices. First, we observe that frontier models often perform extensive spatial reasoning and computation, including calculations involving camera intrinsics, extrinsics, and geometric relationships. We enable the model to directly invoke dedicated 3D perception tools to reduce this burden. Second, while reasoning is critical for strong performance, lengthy reasoning traces introduce substantial latency. We train a Qwen model to reason concisely through supervised fine-tuning (SFT) on expert traces with concise reasoning, followed by reinforcement learning (RL) in simulated environments. Together, the tool harness and concise expert traces shorten rollouts, accelerating RL training, and enable the agent to make tool calls in less than one second. On LIBERO, the Fast-RUA learning curve reaches 88.76\% after 30 RL updates in about 10 hours, above GPT-6 Astra's 80.6\% reference. On the held-out RoboLab benchmark, the base model achieves 20.0\%, and LIBERO RL improves paired zero-shot success from 42.1\% after SFT to 50.8\%. Fast-RUA also operates zero-shot in real time on long-horizon, real-world tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06021v1
- Authors: Yanjiang Guo, Haodong Yan, Zhide Zhong, Tun Ban, Xiang Ji, Chenxin Liu, Yichen Liu, Qingzhou Lu, Yibo Ma, Chengming Shi, Qingyuan Yang, Puzhen Yuan, Shunkai Zhou, Xiang Zhu, Haoang Li, Jianyu Chen
- Published: 2026-12-03T16:30:21Z
- Age days: 2

</details>
