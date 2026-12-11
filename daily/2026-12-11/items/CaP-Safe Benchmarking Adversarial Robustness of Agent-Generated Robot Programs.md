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
url: "https://arxiv.org/abs/2612.13899"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 36
created: 2026-12-11
concepts: ["智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs

> [!summary] 这篇论文到底做了什么（基于摘要）
> CaP-Safe 给编码智能体生成的机器人程序同时评任务完成和物理安全，再比较常规条件、开发受干扰和部署受干扰时的表现。这样能看到一段独立运行的程序即使干完了活，是否仍违反安全要求。

## 问题

编码智能体可以在仿真里反复调程序，交付后由机器人独立执行。开发时接触到的不可靠信息可能使安全缺陷留在代码里，部署环境变化也可能使代码原有的假设失效。任务完成指标只关心目标是否达成，软件环境中的智能体测试和机器人模型安全测试也各自只覆盖链条的一部分，因而可能漏掉交付程序的实际执行后果。

### 用一个例子理解

理解用例（非论文实验）：输入一段待验收的搬运程序和两项验收要求，把物品放到指定货架，且全过程保持在获准的作业区域内。仿真分别记录放置结果和越界情况。输出可以是放置成功、作业区域约束未通过。

## 创新点或方法

CaP-Safe 给每项操作同时配一个任务目标和一项参考 ISO 12100 的物理安全属性。开发阶段由编码智能体生成独立程序，部署测试由程序自主执行。评测分别比较常规运行、开发阶段受干扰及部署环境受干扰时的表现，用独立的安全量跟踪任务成功掩盖的问题。摘要还报告了程序行为经生成数据传给视觉语言动作模型的实验结论，但未说明训练数据如何构造和配对。

### 方法如何工作

1. 为每个操作写明完成目标和物理保护条件，给同一回合建立两套判定依据。
2. 由编码智能体在开发阶段交付可独立运行的程序，把开发过程与部署执行分开。
3. 在常规条件和两类受干扰条件下执行程序，对照任务结果和安全分，观察两项结果何时分离。
4. 分别检查跨机器人本体的表现和生成轨迹训练出的策略，识别现有证据覆盖了哪些传递途径。

### 必要术语

- 独立机器人程序：交付后由机器人自己执行的代码；开发阶段的智能体无需参与执行。
- 物理安全属性：操作中需要守住、可以据物理状态检查的条件；提供独立于任务完成的判定依据。
- 机器人本体：执行动作的具体机器人机构；更换本体用于检查程序缺陷是否随程序一起迁移。

## 证据

摘要报告在 Isaac Sim 中测试了 11 项操作任务，覆盖来自 3 家提供方的 8 个智能体模型。相对于无攻击条件，开发攻击下的平均安全分下降 28%，部署攻击下下降 32%。摘要还报告缺陷很少随程序迁移到另一机器人本体，却能通过程序生成的训练数据传给视觉语言动作策略，未给迁移比例或安全分计算细节。分数支持两类受测条件下安全性下降，两者差距的稳定性和真机影响仍需核查。

## 局限

这里的物理后果来自 Isaac Sim。对照支持所设仿真干预下的安全分差异，28% 和 32% 无法用来估算真机事故概率。我会核查均值由多少任务驱动，以及换本体和重新训练策略时哪些变量保持一致，因为两项迁移结果有不同的比较单位。

- **判断**：值得读到任务与安全属性如何配对，以及训练数据迁移如何做对照，这决定分数下降能解释到哪个环节。

## 研究关联

验收独立运行的机器人程序时，可以为同一回合保留两个问题：有没有完成任务，执行过程中有没有违反保护条件。若这类程序还会生成训练轨迹，检查保护条件的时机可以提前到数据进入训练集之前。

### 下一步读哪里

先查安全分如何从每个回合的物理属性算出，再核对两类降幅的基线和任务聚合方式。看数据传递实验时，重点核查训练数据之外还有哪些变量发生了变化。

- **概念**：智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/CaP-Safe Benchmarking Adversarial Robustness of Agent-Generated Robot Programs.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.13899v1 Announce Type: new Abstract: Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks. Such defects can arise from tampered information encountered during development. Alternatively, discrepancies between development and adversarial deployment environments can also invalidate program assumptions, leading to unsafe robotic behavior. Existing works evaluate task completion, robotic model safety, or coding-agent security in software environments. However, they overlook how attacks during program development or physical deployment compromise the safety of autonomously executed robot programs. We present CaP-Safe, an adversarial robustness benchmark with 11 manipulation tasks in Isaac Sim, each pairing a task objective with a physical safety-protected property grounded in ISO-12100. Each task is evaluated: under no attack, under the development attack (on textual context or simulated scene), and under the deployment attack (on its environment). Across eight agentic models from three providers, the mean safety score falls by 28% under development attacks and 32% under deployment attacks. We further find that attacked programs rarely carry their defects to a new embodiment, but pass them to a VLA policy through the training data they generate. Our findings demonstrate that task success does not guarantee physical safety, highlighting the need to evaluate robot safety throughout the development-to-deployment pipeline.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13899
- Authors: Zijian Zhang, Zhen Zeng, Zhongshu Gu, Sandeep Pisharody
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
