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
url: "https://arxiv.org/abs/2612.17766v1"
published: "2026-12-10T23:14:40Z"
age_days: 4
score: 39
created: 2026-12-15
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Rethinking Exploration in Online RL with Diffusion-Based Robot Policies

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人想通过实际尝试改进动作，随机性太多反而很难试出有效变化。PACE-GRPO 让扩散策略确定性地生成动作，只在一小段执行时间内，给连续动作施加方向一致的偏移。

## 问题

任务是用在线强化学习继续训练已经预训练好的扩散机器人策略。一次动作生成要经历多轮去噪，一次生成又包含多个动作，一个任务还要重复生成许多次。如果每个环节都能随机变化，机器人很难持续尝试一种有意义的行为，例如让整个抓取过程稍微靠左。即使某次成功，也很难判断哪些变化值得保留。

### 用一个例子理解

理解用例（非论文实验）：机器人总从杯柄右侧擦过。某次尝试中，它在接近杯柄的短窗口内，连续几个动作块都向左偏一点，其他阶段照常执行。训练时再将这次抓取结果与其他偏移尝试比较。

## 创新点或方法

作者先在推理阶段研究预训练策略的行为，据此重新安排在线训练时的探索。去噪过程保持确定性，等动作生成完再加噪声。一个动作块里的所有动作共享同一偏移，后续动作块也沿用它，但只在整次任务中的短时间窗口内施加。这样既能形成持续的动作变化，又能保留窗口外原有的执行能力。训练采用 GRPO，根据多次尝试的相对表现更新策略。摘要没有说明具体更新公式，也没交代最终部署时是否保留扰动。

### 方法如何工作

1. 让预训练策略确定性地完成去噪，得到原本计划执行的动作块，保留一个稳定的探索起点。
2. 在一次任务中限定短暂的探索窗口，使随机变化集中在部分执行过程。
3. 窗口内给整个动作块加同一偏移，并延续到后续动作块，让机器人持续尝试一种动作变化。
4. 收集不同尝试的结果，用 GRPO 比较相对表现并更新策略。摘要只说明到此，具体奖励与更新计算待核查。

### 必要术语

- 动作块：策略一次生成的一串连续动作。本文让它们共享偏移，避免相邻动作的扰动互相抵消。
- 去噪：扩散策略逐步把带噪表示变成动作的过程。本文保持该过程确定，另在最终输出上探索。
- GRPO：组相对策略优化，通过比较一组尝试的相对表现来调整策略。本文用它进行在线后训练。

## 证据

摘要报告，作者在 RoboCasa、LIBERO-Plus、DexSuite 三个仿真基准和真机上评估，覆盖世界动作模型、视觉语言动作模型，以及夹爪和灵巧手。PACE-GRPO 优于所比较的先进方法，相对模仿学习起点的增益也大于此前的强化学习方法。消融实验支持三项探索设计各有贡献。摘要未给出分任务指标、增益幅度或交互预算，尚无法判断哪项改动最划算。

## 局限

我最想核查探索窗口如何选取。如果窗口与关键动作经常错开，集中探索可能漏掉真正需要改进的环节。真机结果支持方法具备实际可用性，但摘要不足以判断不同硬件上的收益是否相近。

- **判断**：值得精读探索设计和消融实验，尤其要看固定交互预算后，持续偏移能否比独立噪声更快找到成功动作。

## 研究关联

如果预训练策略已经能完成大部分流程，只在接触或对准时容易失败，值得先试着改变探索的时间跨度和动作相关性。这样可以直接测试，策略缺的是一次连贯调整，还是更多不同的动作尝试。

### 下一步读哪里

先看推理阶段的观察如何导出三项设计，再核查偏移的坐标系、幅度、持续时间和窗口采样方式。最后检查消融是否控制交互次数，以及 GRPO 如何计算受扰动作的更新量。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：39
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Rethinking Exploration in Online RL with Diffusion-Based Robot Policies.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction. However, exploration spans a high-dimensional space across denoising steps, action chunks, and task episodes, making useful behavioral variations difficult to discover. Guided by an inference-time study of pretrained policies, we propose PACE-GRPO (Persistent Action perturbations for Concentrated Exploration), a GRPO-based framework that structures exploration along three dimensions. Output-space perturbation injects noise into the final action output while keeping denoising deterministic. Temporally coherent perturbation applies one action offset to all the actions of a chunk and carries it over to the following chunks. Windowed exploration confines perturbations to a short interval within each episode. We evaluate PACE-GRPO with both a world action model and a vision-language-action model. It outperforms state-of-the-art methods across three simulation benchmarks (RoboCasa, LIBERO-Plus, and DexSuite) and on a real robot, with evaluations spanning grippers and dexterous hands. Ablations show contributions from each exploration component. Compared with prior RL methods, PACE-GRPO achieves larger gains over imitation learning baselines.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17766v1
- Authors: Zeeshan Khan, Javier Alejandro Lopetegui Gonzalez, Paul Pacaud, Shizhe Chen, Cordelia Schmid
- Published: 2026-12-10T23:14:40Z
- Age days: 4

</details>
