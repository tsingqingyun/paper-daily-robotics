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
url: "https://arxiv.org/abs/2612.27944v1"
published: "2026-12-17T05:24:45Z"
age_days: 2
score: 35
created: 2026-12-20
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# ATHENA: A Task-agnostic Harness for Embodied Navigation Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> ATHENA 给视觉语言模型提供感知和移动两类工具，让模型自己决定什么时候仔细看、什么时候调用移动工具、什么时候直接走一步。这样，同一套控制方式就能处理听指令导航、找物品和按照片找地点等任务。

## 问题

不同导航任务需要不同的观察和移动节奏。找物品可能要反复查看角落，按指令行走则需要持续确认路线。已有智能体往往把这些决策写进固定流程，或为每类任务单独设计模块，换任务时就需要重新安排执行逻辑。

### 用一个例子理解

理解用例（非论文实验）：用户要求找到厨房里的红杯子。模型先调用移动工具穿过走廊，到厨房门口后调用感知工具查看台面，发现杯子被水壶挡住一部分，于是直接侧移一步，再观察并决定是否停止。

## 创新点或方法

ATHENA 把流程选择交给视觉语言模型。模型根据任务和当前观测，自行决定调用感知工具、借助移动工具前进，或者直接执行基础动作。作者没有额外训练模型，因此主要改动发生在推理时的工具组织和决策方式上。摘要未说明每种工具能返回哪些信息，也未交代模型如何保存探索历史。

### 方法如何工作

1. 模型接收导航目标和当前观测，判断眼下缺的是目标信息还是位置变化。
2. 需要更多视觉信息时调用感知工具，用返回结果更新对目标和环境的判断。
3. 需要改变位置时选择移动工具或基础动作，让下一次观察来自更合适的位置。
4. 根据新观测继续选择工具或结束任务，使执行顺序能随任务和现场情况改变。

### 必要术语

- 智能体运行框架：连接模型、工具和环境的执行程序；ATHENA 用它让模型自行选择下一步。
- 基础动作：机器人可以直接执行的简单运动；让模型在需要时进行局部调整。
- SR：成功完成任务的比例；其数值取决于基准如何判定任务成功。

## 证据

摘要报告，在覆盖 4 类任务的 6 个基准上，ATHENA 搭配能力不同的视觉语言模型，整体表现优于此前需要实际执行移动的智能体方案。使用 GPT-6-Astra 时，R2R-CE 成功率达到 86.0%。评测配置本身可让成功率相差 12 个百分点。作者还在 Unitree G1 上进行了真实多房间探索，但摘要没有给出真机成功率。

## 局限

作者发现停止前复核和回退没有带来稳定收益，这个结论受模型能力和评测设置影响。尤其要核查那 12 个百分点来自哪些配置变化，否则很难判断不同方法间的分差有多少来自系统设计。

- **判断**：值得优先读评测配置分析和物体搜索失败案例，它们比单个最高成功率更能指导导航系统的取舍。

## 研究关联

做物体搜索时，遇到失败可以先区分机器人有没有走到看得见目标的位置，以及它到了那里能不能认出目标。作者的分析指向感知瓶颈，因此在类似条件下，先排查漏看和误认可能比增加回退逻辑更有效。

### 下一步读哪里

先核查感知工具的输入、输出和调用成本，再对照各基准的停止条件、移动限制与评测配置。最后看作者用什么实验区分感知失败和移动失败。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/ATHENA A Task-agnostic Harness for Embodied Navigation Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Frontier VLMs are increasingly capable of decision making for robotics, offering a promising foundation for agentic navigation across tasks such as instruction following, object search, and locating a place shown in a photo. However, prior agentic harnesses often rely on fixed workflows or task-specific modules. We present ATHENA, a minimal task-agnostic harness that equips VLMs with only two types of tools, perception and movement, without task-specific design. The agent decides when to perceive, when to move with tools, and when to act directly with primitive actions. Without extra training, ATHENA outperforms prior agentic harnesses with real movement on six benchmarks across four task families with VLMs of varying capability, reaching 86.0% SR on R2R-CE with GPT-6-Astra. We further deploy ATHENA on a Unitree G1 for real-world multi-room exploration. Our analysis reveals that evaluation configurations alone can shift success rates by 12 points, that perception rather than movement is the main bottleneck for object search, and that additional components such as stop verification or backtracking do not yield consistent gains, supporting a minimal design.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.27944v1
- Authors: Zeyuan Yang, Jacob Krantz, Zhiheng Li, Zhenghao Peng, Shibo Zhao, Chuang Gan, Chen Feng, Yunsheng Tian
- Published: 2026-12-17T05:24:45Z
- Age days: 2

</details>
