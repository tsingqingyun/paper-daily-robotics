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
url: "https://arxiv.org/abs/2612.37516"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 36
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> RUA-Arena 想测清楚，机器人经过反复练习学到的东西，换个环境还能不能用。它让不同的智能体软件系统分别练习，随后冻结改进成果，再到陌生条件下考试。

## 问题

同一个基础模型配上不同的代码、技能库和记忆管理方式，可能表现得像完全不同的机器人。以往基准通常固定这些软件，只比较基础模型，或者只跟踪一个系统练习前后的进步。这样很难回答一个关键问题，某套软件究竟让机器人学会了可复用的技能，还是只让它越来越熟悉练习场地？

### 用一个例子理解

理解用例（非论文实验）：机器人在厨房反复练习把杯子放进柜子，逐渐保存了寻找把手和开门的操作代码。冻结这些代码后，把它带到布局不同的厨房，再换一种柜门。观察它能否找到新把手并完成收纳，就能检查哪些练习成果可以迁移。

## 创新点或方法

RUA-Arena 把基础模型外面负责组织行动和积累经验的软件系统作为主要比较对象。练习阶段允许系统通过试错改进自己，随后冻结练习所得，再改变测试条件，观察机器人能否直接利用已有成果。这样可以把练习期间获得的能力与测试时继续适应的能力分开。摘要没有说明各系统具体修改哪些组件、是否更新模型权重，以及冻结时如何处理临时记忆。

### 方法如何工作

1. 固定基础模型与观察条件，让不同软件系统面对可比较的任务，减少输入差异造成的干扰。
2. 允许各系统在练习环境中试错，积累各自能够保存和复用的改进成果。
3. 冻结这些成果，防止系统在迁移测试中继续针对新环境练习。
4. 分别改变任务条件并组合多种变化，通过独立验证判断是否成功，再比较不同模型和时间预算下的表现。

### 必要术语

- Harness（智能体软件系统）：围绕基础模型组织代码、技能和记忆的软件，决定机器人如何行动以及如何保存经验。
- 留出测试：练习时不开放的一组任务，用来检查已经获得的能力能否迁移。
- 本体迁移：机器人硬件或身体条件发生变化后，检查原有操作经验是否仍然适用。

## 证据

摘要报告，评测覆盖 7 套软件系统、3 个基础模型、4 种机器人和 8 个室内场景，从 539 个经验证的任务实例中组织了 4,410 回合评测。6 套可适应系统与零样本基线接受场景、物体、任务规则、指令和机器人本体五类变化，以及组合变化的测试。较强基础模型上的最佳系统在留出测试中达到 68.9% 成功率，较弱模型上的改进则陷入停滞。更换基础模型或限制实际运行时间，领先系统也会改变。摘要未给出各基线成功率，因此无法计算具体迁移增益。

## 局限

68.9% 是最佳组合的留出成绩，不能代表所有系统的平均水平。摘要也未交代评测属于仿真还是真机。我尤其想核查弱模型停滞的原因，可能涉及生成技能、调用工具或利用记忆等不同环节，现有结果无法区分。

- **判断**：值得精读评测协议和分组结果，尤其是基础模型与时间预算改变后排名如何变化，这直接影响我们该怎样比较自改进算法。

## 研究关联

如果要判断一种记忆机制是否值得保留，可以让它在熟悉环境中积累经验，然后停止写入，分别更换物体、规则和机器人。这样更容易发现它记住的是具体位置、任务流程，还是能跨条件复用的操作知识。

### 下一步读哪里

先查练习预算和冻结规则，再看每种变化下相对于零样本基线的增益。最后核查运行时间是否包含模型调用、环境交互和代码执行，以及验证器如何与智能体隔离。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/RUA-Arena Benchmarking Recursive Self-Improvement for Robot-Use Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.37516v2 Announce Type: replace Abstract: Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,410 evaluation episodes drawn from 539 verified instances. Under a Practice $\rightarrow$ Freeze $\rightarrow$ Transfer protocol, six adaptive harnesses and a zero-shot baseline are evaluated across five targeted shifts in scene, object, task rule, instruction, and embodiment, plus a compositional split, under RGB-only observation and isolated verification. Our evaluations show that self-improvement transfers strongly on capable base models, where the best adaptive harness reaches 68.9% held-out success, but stalls on weaker ones. The leading harness also shifts across base models and under wall-clock time constraints. The project page and leaderboard are available at https://xwzhang221.github.io/RUA-Arena/.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.37516
- Authors: Xingwu Zhang, Jingyi Zhang, Yuxi Wei, Fan Feng, Duanyang Du, Changxu Wei, Zhiyu Zheng, Dongzhou Cheng, Xiaojuan Qi, Jiangning Zhang, Jiaxing Huang
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
