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
url: "https://arxiv.org/abs/2611.39572v1"
published: "2026-11-29T11:42:09Z"
age_days: 1
score: 37
created: 2026-12-01
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# Agentic Robotics: A Functional Perspective

> [!summary] 这篇论文到底做了什么（基于摘要）
> Agentic Robotics: A Functional Perspective 用一项任务如何被观察、决策、执行和纠正来读机器人研究。它尤其关注机器人怎样利用行动反馈，以及实验中哪些能力其实由外部信息或执行支持提供。

## 问题

机器人即使能解释目标并给出计划，也可能看不准现场状态、选到身体做不到的动作，或者在动作失败后无法判断下一步。不同论文又可能在人工提供状态、技能或执行支持的程度上差别很大，单看报告的任务表现，很难判断机器人自己承担了哪部分工作。

### 用一个例子理解

理解用例（非论文实验）：机器人把杯子放上架子，发现预定位置被占。输入是任务目标和新观测，系统更新架子状态，改选可达位置，再执行并检查杯子是否放稳。若它还据此改写放杯技能，并在之后的任务中复用，这就多了一层需要单独验证的能力改进。

## 创新点或方法

这是一篇综述。作者沿四个环节查看不同系统：感知与状态表示、动作接口与执行要求、决策规划与协调、闭环反馈与能力改进。沿着这些环节追踪信息，可以看出基础模型、经典机器人方法和学习策略各接手哪一步。作者还讨论执行反馈如何进入技能、程序或模型的更新。文中涉及不同系统的训练与运行方式，摘要未提供统一的训练或推理流程。

### 方法如何工作

1. 先追踪机器人从哪些传感或外部信息获得状态，确认它据何作判断。
2. 检查动作接口能调用什么，再看决策模块如何从可执行动作中选择与排序。
3. 沿执行后的观测查看系统如何识别结果、纠正当前任务，并判断反馈是否进一步改变技能、程序或模型。
4. 对照原论文的任务条件和外部支持，判断评测覆盖了上述哪些能力。

### 必要术语

- 动作接口：决策层能要求执行层做哪些事；综述用它检查高层计划能否落到机器人的实际能力上。
- 闭环反馈：执行后的新信息进入后续决策；综述用它分析机器人怎样检查和修正任务。
- 能力改进：反馈引起技能、程序或模型的变化；综述关注如何把这种变化与一次执行中的调整分别评估。

## 证据

摘要说明综述检查了现有基准和已报告结果，评估它们怎样衡量任务执行及能力改进，并考虑任务难度、运行条件和外部支持。摘要未列具体基准、结果数值、文献纳入标准或统一比较方法。能据此理解综述采用的分析维度，要判断某种系统设计是否证实有效，仍需回到对应的原始实验。

## 局限

跨论文比较时，任务设置、仿真或真机条件以及外部支持都可能与成绩一起变化。摘要不足以判断综述怎样处理这些差异，尤其难据此把性能差异归因给某一个决策模块。

- **判断**：适合先读功能划分，再挑一个反馈改进案例追到原始实验，看作者如何证明能力确实发生了变化。

## 研究关联

读到机器人会自我纠正时，可以追着一次失败问：失败由谁发现，下一步由谁选择，原有技能有没有发生改变。当前任务里重新规划和让以后的任务也受益，需要不同证据；把两者分开看，能判断实验到底测到了哪种能力。

### 下一步读哪里

找一个具体系统，顺着同一次执行核查观测来源、可调用动作、失败判据和反馈去向。阅读评测部分时，重点看哪些支持来自人或环境，以及声称有改进的系统是否在随后的任务中重测。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：37
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Agentic Robotics A Functional Perspective.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Agentic robotics studies how robots autonomously select and coordinate available capabilities to achieve goals, using interaction feedback to revise their behavior. Recent foundation models offer new ways to interpret goals, plan actions, and assess outcomes, but translating these abilities into effective physical behavior requires decisions grounded in the robot's observations, execution capabilities, and operating constraints. This survey investigates how recent robotic systems address this challenge through four functional aspects: perception and state representation; action interfaces and execution requirements; decision-making, planning, and coordination; and closed-loop feedback and capability improvement. Across these aspects, we analyze how foundation models, classical robotic methods, and learned policies contribute to acquiring relevant information, choosing feasible actions, and adjusting execution in agentic robotic pipelines. Within these pipelines, we further investigate how closed-loop feedback connects task execution with capability improvement, including changes to skills, programs, and models. We review benchmarks and reported results to assess how existing evaluations measure agentic execution and capability improvement, accounting for task demands, operating conditions, and externally provided information and execution support. We conclude by outlining research directions for reliable agentic execution and capability improvement, emphasizing how to perform evaluation reliably across tasks in real-world operation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39572v1
- Authors: Shaoli Hu, Kaichen Zhou, Xuan Qi, Yuhong Zhao, Yue Ma, Feng Chen, Yuelei Li, Zhuoyang Liu, Ao Qu, Mazeyu Ji, Ruihai Wu, Xiaomeng Hu, Zhiqin Yang, Chenxin Li, Tsung-Yi Ho, Zhiyong Fan, Qifeng Chen, Jinhua Zhao, Wenhan Luo, Mengyu Wang, Paul Liang, Fangneng Zhan
- Published: 2026-11-29T11:42:09Z
- Age days: 1

</details>
