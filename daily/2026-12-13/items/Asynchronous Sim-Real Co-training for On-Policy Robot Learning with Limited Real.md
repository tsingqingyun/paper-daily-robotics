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
url: "https://arxiv.org/abs/2612.16584v1"
published: "2026-12-10T11:42:27Z"
age_days: 2
score: 25
created: 2026-12-13
concepts: ["世界模型", "机器人学习"]
---

# Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware

> [!summary] 这篇论文到底做了什么（基于摘要）
> ASRC 让一台真机断断续续采数据时，仿真和策略训练还能继续跑。它按真机数据的可用量调整训练配比，优先保留较新的轨迹，并在 PPO 更新时处理采集策略落后于当前策略的问题。

## 问题

任务是用在线交互继续改善已经能做操作任务的机器人策略。仿真能并行采样，单台真机却会因复位和等待操作者反馈而停下来。若每轮都等齐固定数量的真机样本，训练会跟着慢下来。若放开采集和更新的同步，真机跑完一段轨迹时，训练端的策略又可能已变了几个版本。这对依赖近期策略数据的 PPO 尤其棘手。

### 用一个例子理解

理解用例（非论文实验）：真机练习把盒子推入定位槽，操作者要停下来复位。仿真继续收集轨迹，更新器按当前可用量调整真机样本占比。真机恢复后，新轨迹优先留在缓冲区，优化器考虑生成它们时的策略版本，再更新推盒策略。

## 创新点或方法

训练时，ASRC 让仿真采集、真机采集和优化各自推进。每次更新根据手头的真机数据调整其占比，并把比例限制在预设上下界内。缓冲区优先保留新轨迹，PPO 优化则进一步考虑采样时的策略和更新时的策略之间的滞后，具体处理公式在摘要中未说明。方法可直接更新策略，也可冻结 π₀.₅，只学对其动作的残差修正。推理时由训练后的策略出动作，残差设定下则由冻结模型与所学修正共同决定动作。

### 方法如何工作

1. 把仿真和真机采集从优化中解耦，让一侧暂停时另一侧仍能产出轨迹。
2. 在给定范围内按可用量选取真机样本，并优先留下最近采到的轨迹，减少旧经验在更新中的占比。
3. 在 PPO 更新时考虑采样与更新之间的策略滞后，输出下一版完整策略或对冻结模型的动作修正。

### 必要术语

- 在策略学习：主要用当前策略或足够接近它的策略采到的经验做更新；这要求 ASRC 管住轨迹的新鲜度。
- 策略滞后：生成轨迹的策略版本落后于正在更新的版本；异步采集使两者容易拉开。
- 残差适配：保留原模型并学习对其动作的修正；论文将它用于冻结的 π₀.₅。

## 证据

摘要报告了三项真机操作任务。ASRC 在每项任务及所测策略设定下取得较高的最终成功率，优于仅用真机、静态和离策略基线，并报告了执行更快、更一致，以及按现实耗时衡量的策略改进更快。摘要未给任务名称、具体成功率、耗时或波动幅度，也未定义静态基线固定了什么。这些结果支持它在所测单机设置下胜过所选基线。

## 局限

值得核查的是各基线拿到的真机交互量和操作者时间是否对齐。总体比较支持整套训练流程有效，摘要里的结果还无法判断，收益有多少来自异步调度，又有多少来自按可用量混采或处理策略滞后。

- **判断**：有单机在线微调需求时，值得读到采样规则和 PPO 损失。两者决定真机暂停采集时还能更新多久，以及迟到的轨迹还能用多久。

## 研究关联

做在线学习时，真机数据的数量、混合比例和采样时的策略版本影响不同。遇到复位耗时不定的任务，可以让训练配比随可用量变化，同时单独约束旧轨迹能影响当前策略多久。

### 下一步读哪里

先查真机样本比例的上下界和数据不足时的行为，再查 PPO 怎样使用采样版本。读实验时核查墙钟时间是否包含复位与操作者等待，并确认基线是否共享真机交互预算。

- **概念**：世界模型 机器人学习
- **筛选分数**：25
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Improving an already capable robot policy through online interaction is challenging when only a single physical robot is available. While simulation can supply parallel rollouts, physical collection is slow and intermittently interrupted by resets and operator feedback, complicating PPO-style fine-tuning that requires both real-world grounding and fresh on-policy data. We present Asynchronous Sim-Real Co-training (ASRC), a framework that enables continuous, on-policy sim-real learning under limited real hardware. ASRC operates as a three-stage pipeline: asynchronous collection decouples simulated and physical rollouts from optimization so neither domain stalls on the other, availability-aware sampling adapts the real-data fraction within prescribed bounds and uses latest-first eviction to prioritize fresh rollouts, and decoupled PPO optimization accounts for policy lag across asynchronous updates for both direct policy learning and residual adaptation of a frozen $π_{0.5}$ model. Across three physical manipulation tasks, ASRC achieves high final success in every task and policy setting, substantially outperforming real-only, static, and off-policy baselines while executing tasks faster and more consistently and accelerating wall-clock policy improvement.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16584v1
- Authors: Liangzhi Shi, Yinghan Wang, Yitao Wang, Bingwen Wei, Hongzhi Zang, Jiakai Zhou, Yajun Gao, Xinlei Chen, Tongtong Cao, Chao Yu, Yu Wang
- Published: 2026-12-10T11:42:27Z
- Age days: 2

</details>
