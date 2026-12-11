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
url: "https://arxiv.org/abs/2612.13810"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 42
created: 2026-12-11
concepts: ["智能体 Agent", "视觉语言动作模型 VLA"]
---

# Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations

> [!summary] 这篇论文到底做了什么（基于摘要）
> Hy-Embodied-Apexio-1.0 让机器人持续感知、控制和预测，把复杂规划留到子目标完成或实际情况偏离预测时。控制循环直接读取已缓存的目标，因此每一步都能继续运行。

## 问题

在开放环境里持续运行的机器人，要判断何时行动、等待或重规划。每一步都调用高层推理会拖慢响应。按固定间隔检查也有两难，空场景会白查，关键事件又可能发生在两次检查之间。

### 用一个例子理解

理解用例（非论文实验）：机械臂在工位等托盘到位，控制循环持续读取画面，预测当前场景短时间内会保持稳定。托盘被移入后，观测与预测出现偏差，系统唤醒认知层重审任务。更新后的目标写入缓存，控制循环随后据此开始操作。

## 创新点或方法

Cognition-Sys2 负责复杂规划和升级事件，Cognition-Sys1 把例行请求及子目标对应到当前场景，形成控制循环外缓存的目标词元。运行时，PerAction 持续更新。感知专家不读目标，动作专家读取目标来控制并估计进度，预测专家根据动作预测物理后果，执行和待机期间都运行。预测偏差或子目标完成会唤醒认知层。训练方面，摘要称模型家族用最多 30.6k 有效小时的跨本体机器人和人类数据预训练，未说明各专家的训练目标或唤醒阈值。

### 方法如何工作

1. 复杂任务交给 Sys2 规划，Sys1 将例行请求和子目标对应到当前场景，产生可缓存的目标词元。
2. 感知专家持续更新场景信息，动作专家读取目标词元来输出控制并估计进度。
3. 预测专家以动作作为条件预判物理后果，让系统在执行和等待时都有可比较的预期。
4. 实际情况偏离预测或子目标完成时，唤醒认知层重新评估，必要时把新目标写回缓存。

### 必要术语

- 目标词元：控制模型能读取的目标表示；本文将它缓存在控制循环之外，供多步操作复用。
- 预测偏差：对物理后果的预期与后来观测之间的差别；本文用它触发高层重新评估。
- PerAction：持续运行的感知与动作核心；本文将感知、控制和预测放在这一层。

## 证据

据摘要，连续真机运行中，系统与定时轮询同为 95% 成功率，Sys2 输入词元速率降低 74%。测试中所有场景事件均被检测到，空场景待机唤醒率为 5%。不同规模的动作延迟为 7.8–28.1 毫秒，快于所比较的 VLA 和 WAM。RoboTwin 2.0 仿真中，旗舰模型在 Sys2 指导下平均成功率为 79.4%，Clean-to-Random 为 71.3%。另一项真机操作对比为 83.3% 对 pi0.5 的 66.7%。

## 局限

摘要中的全事件检出限于该连续运行测试。我会核查测试有多少事件、哪些变化会触发唤醒，以及调低误唤醒是否会增加漏报。输入词元下降也只衡量 Sys2 的输入开销，整机成本还取决于持续运行的预测模块。

- **判断**：值得读到唤醒规则和连续运行对照，因为它们决定了省下的高层调用是否会拖慢关键事件的响应。

## 研究关联

持续运行的机器人可以把两种时钟分开设计。低层按控制所需频率持续运行，高层调用频率由环境变化和任务进度决定。这个做法适合动作时延敏感、同时又有较长等待阶段的任务。

### 下一步读哪里

先核查预测偏差如何度量、需要持续多久才会升级，以及待机时预测专家接收什么动作条件。再看轮询频率、事件分母和延迟测量是否包含唤醒后的规划时间。

- **概念**：智能体 Agent 视觉语言动作模型 VLA
- **筛选分数**：42
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/Hy-Embodied-Apexio-1.0 Always-On Perceptual Embodied X-agent for Interactive Ope.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.13810v1 Announce Type: new Abstract: Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an always-on perception-action (PerAction) core via top-down delegation and bottom-up escalation. Cognition-Sys2 handles deliberative planning for complex tasks and escalated events, while Cognition-Sys1 grounds routine requests and subgoals in the current scene as goal tokens cached outside the control loop. PerAction unifies three experts in a latent Mixture-of-Transformers (MoT) backbone: a goal-blind Perception Expert, a goal-conditioned Action Expert for control and progress estimation, and an action-conditioned, goal-isolated Prediction Expert forecasting physical consequences during execution and standby. Prediction discrepancies or subgoal completion wake cognition on demand to reassess and re-plan. We pre-train this model family on up to 30.6k effective hours of cross-embodiment robot and human data. In continuous real-world operation, it matches periodic polling at 95% success while cutting Cognition-Sys2's input-token rate by 74%, and detects every scene event with only 5% empty-scene standby wake-ups. Out-of-loop goal caching keeps action latency at 7.8-28.1 ms across scales, faster than all compared VLAs and WAMs. On RoboTwin 2.0, with Cognition-Sys2 guidance, our flagship model reaches 79.4% average success (71.3% Clean-to-Random) at low latency, leading all compared baselines; in real-robot manipulation, it surpasses $\pi_{0.5}$ by 16.6 percentage points (83.3% vs. 66.7%).

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13810
- Authors: Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin, Minghui Wang, Yubo Dong, Kaixuan Wang, Xingyu Zhou, Mingming Yu, Lingzhu Xiang, Ling Chen, Yajuan Zhu, Yueyu Long, Yuchen Si, Zisheng Lu, He Zhang, Zhengyou Zhang
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
