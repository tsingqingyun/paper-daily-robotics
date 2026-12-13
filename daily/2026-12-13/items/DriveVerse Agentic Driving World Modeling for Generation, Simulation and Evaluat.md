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
url: "https://arxiv.org/abs/2612.17071v1"
published: "2026-12-10T16:48:38Z"
age_days: 2
score: 27
created: 2026-12-13
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation

> [!summary] 这篇论文到底做了什么（基于摘要）
> DriveVerse 让交通参与者在仿真运行中接受在线控制，使被测驾驶策略的行动能影响下一步遇到的情景。它还用成功的参考驾驶轨迹检验所构造的复杂场景是否至少存在一条可行走法。

## 问题

驾驶视频生成器可以按给定布局和轨迹合成路况，但谁何时切入、其他车怎样反应，常由外部脚本预先提供。评测需要被测策略作出动作后，交通世界随之推进，否则很难考察策略能不能处理由自身行动参与塑造的连续冲突。自动生成的困难场景还得能区分策略失败和关卡本身无解。

### 用一个例子理解

理解用例（非论文实验）：输入一段道路布局，安排前车减速与邻车并线同时发生。被测车先减速，交通执行层据此推进状态，多视角生成器输出更新后的画面，策略继续驾驶。输出是完整运行记录及通过判定，可以和一条成功参考轨迹并排检查。

## 创新点或方法

DriveVerse 把视觉语言子智能体、交通执行层和多视角视频生成器接入同一仿真流程。内循环组织交通事件、在线控制参与者、更新世界状态并合成新视角，供驾驶策略继续交互。外循环检查参考驾驶能否通过，利用经验记忆指导后续场景构造。摘要描述的是运行时的交互和场景改进流程，未说明各组件如何训练或经验如何检索。

### 方法如何工作

1. 构造含多个交通冲突的场景，让被测策略面对需要连续作出反应的事件。
2. 运行时在线控制参与者并更新交通状态，让后续情景随着交互推进。
3. 根据更新状态生成多视角画面，使驾驶策略可以继续采取动作。
4. 检查参考运行能否通过，用评估和经验记忆指导后续构造。摘要只说明到此，筛选阈值未交代。

### 必要术语

- 闭环仿真：策略动作改变未来状态，未来状态又进入策略；本文用它测试连续驾驶决策。
- 参考运行：参考策略从头执行场景得到的轨迹；成功运行给出场景可通过的实例。
- 复合交通冲突：同一场景中需要同时应对的多个交通事件；它是本文基准的主要压力来源。

## 证据

摘要报告，基准含 90 个以 Waymo 数据为依据的复合交通冲突场景，每个场景都有一条成功的参考运行。8 种驾驶策略配置合计运行 720 次闭环仿真，成功率为 20%–50%。摘要另称测试了定向在线控制、参考策略能力和经验引导的场景改进，未给指标、基线姓名或分项结果。成功率说明这些配置在该基准上经常失败，摘要未提供足够信息归因到感知、规划或控制。

## 局限

成功参考轨迹给出的可解性限于采用的仿真规则。我的待核查问题是参考策略与被测策略能看到的信息和可用动作是否相当，以及在线控制的参与者是否保持在合理行为范围内。仿真成功率本身无法估计道路上的成功率。

- **判断**：值得读到基准筛选规则和闭环时序，尤其要确认参考策略与被测策略面对的可观测信息是否一致。

## 研究关联

构造压力测试时，可以给每个场景保存一条可回放的成功轨迹。它为“场景在这些规则下能通过”提供了直接证据，也给复盘留下一个参照，可以检查被测策略从哪一步开始失去可行选择。

### 下一步读哪里

先查被测车动作如何进入下一步交通更新，以及视频与仿真状态怎样同步。再查什么算成功、参考策略能访问哪些信息、经验记忆如何改变下一轮场景。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：27
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/DriveVerse Agentic Driving World Modeling for Generation, Simulation and Evaluat.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Controllable video generation synthesizes high-fidelity driving views, offering a promising foundation for interactive driving simulation. However, traffic events and participant behavior remain encoded in externally supplied layouts and trajectories rather than generated autonomously as the world evolves. We introduce DriveVerse, an agentic driving world model that autonomously constructs safety-critical scenarios and supports closed-loop interaction with driving policies. Built around a shared harness, DriveVerse integrates VLM-based subagents, a traffic execution layer, and a controllable multi-view video generator. Its inner interaction loop couples event composition, online actor control, state updates, and multi-view synthesis, while its outer refinement loop uses reference-grounded solvability assessment and experience memory to guide scenario construction. Using this framework, we construct the DriveVerse Benchmark of 90 Waymo-grounded scenarios featuring compound traffic conflicts, each supported by a successful reference rollout. Across 720 closed-loop rollouts, eight driving-policy configurations achieve success rates of only 20--50%, exposing substantial capability gaps. Further experiments validate targeted online actor control, reference-policy competence, and experience-guided scenario refinement. Our pipeline and benchmark will be publicly released.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17071v1
- Authors: Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen
- Published: 2026-12-10T16:48:38Z
- Age days: 2

</details>
