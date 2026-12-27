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
url: "https://arxiv.org/abs/2612.41437v1"
published: "2026-12-24T18:58:11Z"
age_days: 2
score: 35
created: 2026-12-27
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "机器人学习"]
---

# RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> RUA-R1 让机器人在多个仿真器里自己试错，并随能力变化调整练习内容。训练越久，持续加入不同物理条件和难度合适的任务，越有助于避免在熟悉环境里反复练习却不再进步。

## 问题

在同一仿真器中增加任务，机器人仍然面对同一套物理模型。换用多个仿真器后，画面、动力学和机器人身体都可能不同，同一个动作也未必产生相同效果。不同任务的耗时还相差很大，训练容易被慢任务拖住。

### 用一个例子理解

理解用例（非论文实验）：给不同机械臂同一条拉抽屉指令。系统把把手位置转到共享坐标系，让机器人尝试一段拉动动作，再依据成败更新策略。若轻抽屉已能稳定拉开，后续练习可以更多覆盖阻力较大的情况。

## 创新点或方法

作者从 Qwen3.8-27B 出发，只靠在线强化学习训练操作能力。RUA-Harness 用三维几何感知、统一坐标系和连续动作片段帮助不同机器人探索。RUA-Infra 协调耗时不同的异步试验。DAGPO 让策略异步更新，同时逐步调整采样重点，让训练继续覆盖当前能力边缘的任务。部署时直接把学到的策略迁移到新平台，摘要未说明各平台需要怎样配置控制接口。

### 方法如何工作

1. 把不同机器人的观察转成可比较的几何信息，为跨平台动作探索提供共同参照。
2. 一次执行一小段连续动作，观察操作结果，收集强化学习需要的反馈。
3. 异步接收快慢不同的试验结果，协调各环境贡献的经验，减少等待。
4. 根据学习进展调整练习范围并更新策略，再到未见扰动、仿真器和机器人上检验迁移。

### 必要术语

- 在线强化学习：模型边尝试边根据结果更新；这里用来替代教师操作示范。
- 前沿采样：优先练习当前能力边缘的任务；用来减少在已熟练任务上的重复投入。
- 零样本迁移：不先用目标任务或平台的额外训练样本更新策略就进行测试；用于检验已有能力能否直接复用。

## 证据

据摘要，训练覆盖 7 个仿真器、5 种物理引擎、10 种机器人形态和 13,890 个场景，单回合耗时差距达 20 倍。固定更新预算时，增加仿真器有利于样本效率和迁移。扩大交互量后，固定环境均匀采样趋于停滞，扩大覆盖并配合前沿采样仍有收益。四个仿真基准平均成功率为 80.0%，比基础模型高 60.1 个百分点，其中 LIBERO 为 89.0%，零样本 LIBERO-PRO 为 88.3%。四个真机平台的配对试验中表现与 GPT-6 Astra 相当，端到端最高加速 3.1 倍。

## 局限

固定更新次数未必意味着相同的仿真成本。大规模实验同时改变环境覆盖和采样策略，各自贡献多少还需核查。摘要没有给出真机绝对成功率、配对次数或平均加速比。

- **判断**：值得精读训练规模曲线和采样对照，尤其适合用来判断下一笔仿真预算该花在哪里。

## 研究关联

当增加训练回合已经收效甚微，可以先统计机器人在哪些物理条件下仍会失败，再决定增加环境种类还是调整任务采样。这个判断比单看累计交互量更有用。

### 下一步读哪里

优先核查怎样判断任务处于能力边缘、异步返回的旧策略经验如何处理，以及不同仿真器数量下是否同时报告交互量和实际训练时间。

- **概念**：多模态基础模型 智能体 Agent 世界模型 机器人学习
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/RUA-R1 Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. To support learning at this scale, RUA-Harness enables cross-embodiment exploration through 3D geometric perception, action chunking, and a shared coordinate frame; RUA-Infra balances asynchronous rollouts despite a 20x episode-duration skew; and DAGPO (Decoupled Asynchronous Group Policy Optimization) pairs asynchronous optimization with a progressive frontier curriculum. Our central finding is that simulator diversity changes how physical generalization scales with experience. At a fixed update budget, training on more simulators improves sample efficiency and transfer. As interaction scales, uniform training in fixed domains plateaus, whereas pairing broader simulator and task coverage with frontier sampling sustains gains across unseen perturbations, simulators, and embodiments. Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 percentage points over Qwen3.8-27B), achieving 89.0% on LIBERO and 88.3% on zero-shot LIBERO-PRO while preserving general multimodal, math, and coding capabilities. RUA-R1 transfers zero-shot to four single- and dual-arm physical robot platforms, matching GPT-6 Astra in paired trials with up to a 3.1x end-to-end speedup.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.41437v1
- Authors: Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin, Chunyang Zhu, Zhen Guo, Zhanpeng Huang, Ranwen Jia, Caizimu Shen, Jialin Zhang, Xu Fu, Lei Ke, Zhijun Chen, Yanghao Li, Wenhao Tang, Wenbo Li, Yinuo Chen, Qi Yao, Ke Yang, Weiyang Wang, Shengbang Liu, Yufan Chen, Haoyang Yu, Tianlin Li, Quanlu Zhang, Boxun Li, Feng Gao, Chao Yu, Yu Wang
- Published: 2026-12-24T18:58:11Z
- Age days: 2

</details>
