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
url: "https://arxiv.org/abs/2612.10332v1"
published: "2026-12-07T04:44:47Z"
age_days: 1
score: 33
created: 2026-12-09
concepts: ["智能体 Agent", "机器人学习"]
---

# Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人模仿专家学会了正常操作，却可能在走偏后不知道怎么接着做。Code as DAgger 让通用智能体为每个任务一次写好扰动和纠正程序，再反复运行这段程序，为策略补上恢复示范。

## 问题

专家示范通常沿着顺利完成任务的路径走。策略自己执行时，一个小偏差会改变下一步看到的状态，接下来的动作又可能把偏差放大。DAgger 会在策略实际访问的状态上补专家纠正，但常需要人介入。改用通用智能体逐次指导可以减少人工参与，却把查询延迟和成本带进每次采集。

### 用一个例子理解

理解用例（非论文实验）。输入是机械臂往托盘里放杯子的任务和几条执行轨迹，其中一条在杯子偏离托盘槽口时仍继续下放。智能体为采集写一段程序，在部分尝试中制造横向偏差，再示范把杯子移回槽口上方后下放。输出是包含偏差状态及其纠正动作的训练数据。

## 创新点或方法

原来要在执行过程中反复问专家或智能体该怎么救场。本文把部分判断提前：通用智能体先看任务结构和少量执行轨迹，找出已经发生的失败，并预想还可能出现的偏差，然后为该任务写一段可复用程序。采集时，程序主动把策略带到更多状态，再执行纠正动作。后续采集可以直接运行代码，无需再次查询智能体。作者用收集到的恢复数据训练通用机器人策略。摘要未说明部署评测时是否仍运行该程序。

### 方法如何工作

1. 读取任务结构和少量策略轨迹，形成已见失败与潜在失败的列表，确定要补哪些状态。
2. 把针对这些状态的扰动和纠正写进同一程序，让后续采集可以重复执行。
3. 运行程序，把策略带到正常执行较少遇到的状态，再记录纠正动作，得到恢复示范。
4. 用恢复数据训练通用策略，让策略在遇到类似偏差时有动作可学。

### 必要术语

- DAgger：在策略自己走到的状态上补专家动作，再用这些数据训练策略；本文用代码批量采集这类纠正。
- 分布外状态：训练数据很少覆盖、策略执行时却可能遇到的状态；本文用扰动主动增加这些状态的覆盖。

## 证据

摘要报告，在 RoboDojo 的 6 个任务中，评测包含 Clean 和 Random 两种条件。与专家示范训练的 π₀.₅ 相比，平均任务成功率从 25.7% 升至 59.3%，平均恢复成功率从 23.3% 升至 52.0%。这些均值支持该设置下任务完成和恢复表现均有改善。摘要未给出逐任务或逐条件结果、恢复成功的判定方式、仿真与真机的划分，也未量化采集成本。

## 局限

作者明确指出逐次查询智能体有延迟和成本，摘要未量化程序生成、调试与运行的总开销。最影响判断的是，收益有多少来自主动扰动，有多少来自加入纠正示范。汇总结果无法拆开这两项，也无法据此判断真机表现。

- **判断**：值得读到数据采集流程和消融实验，尤其要确认补进训练集的纠正动作能否教会策略处理它自己容易犯的错。

## 研究关联

如果一类失误会重复出现，而且能用可观测条件识别、用可执行动作纠正，就可以把一次复杂的失败分析变成可反复采集的训练数据。值得借鉴的是让同一程序同时负责制造偏差和示范怎样从偏差中恢复。

### 下一步读哪里

先核查程序能读取哪些状态、能调用什么动作，以及纠正是否依赖部署策略拿不到的信息。再查有没有分别去掉扰动和纠正的对照，以及评测时是否只运行训练后的策略。

- **概念**：智能体 Agent 机器人学习
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/Code as DAgger Teaching Robot Policies to Recover through Agentic Coding.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

End-to-end robot policies trained on expert demonstrations via imitation learning have achieved great success across wide range of tasks. However, small errors can compound during rollouts, leading policies into out-of-distribution (OOD) states from which they struggle to recover. Dataset Aggregation (DAgger) addresses this problem by collecting expert corrections on states visited by the policy, often with a human in the loop. More recently, generalist agents have been used to provide recovery guidance, but querying them repeatedly during rollouts incurs substantial latency and cost. We introduce Code as DAgger, a framework that uses reusable code to help robot policies learn recovery behaviors efficiently. For each task, a generalist agent analyzes the task structure and a small set of policy rollouts to identify observed failures and anticipate potential ones. It then synthesizes a single program that introduces perturbations to broaden the range of states the policy encounters, and executes recovery actions. Once generated, the program runs autonomously during subsequent rollouts without further agent calls. This approach automates the collection of targeted recovery data and enables us to train a generalist robot policy that recovers more reliably from failures. Across six RoboDojo tasks under Clean and Random conditions, our method improves average task success from 25.7\% to 59.3\% and recovery success from 23.3\% to 52.0\% compared with an expert-trained $π_{0.5}$. Project page: https://shunkaizhou.github.io/code-as-dagger/

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.10332v1
- Authors: Shunkai Zhou, Puzhen Yuan, Yanjiang Guo, Yingdian Cao, Jianyu Chen, Hongbin Zha
- Published: 2026-12-07T04:44:47Z
- Age days: 1

</details>
