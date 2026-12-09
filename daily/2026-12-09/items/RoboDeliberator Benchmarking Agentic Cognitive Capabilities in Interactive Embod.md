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
url: "https://arxiv.org/abs/2612.10561v1"
published: "2026-12-07T07:58:36Z"
age_days: 1
score: 38
created: 2026-12-09
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# RoboDeliberator: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks

> [!summary] 这篇论文到底做了什么（基于摘要）
> RoboDeliberator 把人形机器人智能体的测试分成基本交互、单项能力和多步协作。结合执行轨迹看分数，可以追查智能体究竟卡在找信息、记信息、判断物理关系，还是确认动作结果。

## 问题

智能体没有完成任务，可能是最基本的交互就失败了，也可能是它认错物体、忘了先前看到的东西，或动作失败后继续重复。一个总成功率把这些情况都记成失败，很难回答该改哪一步。论文要测的是智能体在交互中怎样获取和使用信息，以及这些能力能否在互相依赖的步骤里接起来。

### 用一个例子理解

理解用例（非论文实验）：要求智能体找出放在某个柜子里的杯子并送到桌上。它用第一视角检查柜子，记住看过的位置，尝试打开挡住杯子的柜门，再确认杯子是否已放好。如果门没打开，执行轨迹能显示它是换了策略，还是反复提交同一个动作。

## 创新点或方法

RoboDeliberator 用 L0 测基本交互，用 L1 的受控任务分别突出主动获取信息、记忆、物理推理、验证与恢复，再用 L2 要求智能体在相互依赖的步骤中协调多项能力。运行测试时，各智能体根据第一视角和执行反馈，通过统一的中层动作接口做任务决策，无法直接读取仿真内部状态。中层接口屏蔽底层电机控制。摘要描述了测试运行方式，各配置的训练和适配流程需要查正文。

### 方法如何工作

1. 先测基本交互，记录智能体能否通过共享接口完成后续任务依赖的操作。
2. 让智能体执行各自突出一种能力的受控任务，用分项成绩定位薄弱环节。
3. 在多步任务里让智能体根据第一视角和执行反馈反复决策，测它能否把几种能力接起来。
4. 把成功率与人类参照和实际轨迹一起看，区分可观察的失败行为与仍需验证的失败原因。

### 必要术语

- 中层动作接口：智能体选择任务动作，底层负责运动控制；本文用共享接口比较上层决策。
- 主动获取信息：通过行动取得当前看不到的信息；本文把它作为一项独立测试的能力。
- 验证与恢复：检查动作是否达到预期，失败时调整后续行动；本文用它考察智能体如何处理执行反馈。

## 证据

摘要报告，基准在基于 BEHAVIOR 的人形机器人仿真中包含 240 项交互任务，评了 24 种智能体配置，并在同一批任务上采集人类参考成绩。L1 上，领先配置 GPT-6 Astra with Codex 达到人类平均的 85.0%，总均分相近的系统也呈现出不同的单项能力表现。在 20 项 L2 任务上，该配置成功率为 60.0%，人类为 93.3%。轨迹分析发现重复受阻动作、认错目标和漏掉完成验证等现象。

## 局限

作者将测试设定在仿真中，并用中层接口抽象掉电机控制，因此成绩对应的是该接口下的任务决策。L2 的人机差距与轨迹中的失败行为提供了诊断线索，仍需对照干预才能确定某种行为造成了多少失败。摘要也未给人类参考成绩的参与人数和试次。

- **判断**：值得细读 L1 的任务控制和 L2 的失败轨迹，因为这两处决定分数差异能否指向具体的系统改动。

## 研究关联

设计智能体评测时，可以先给一种能力安排受控任务，再让它和其他能力一起出现在同一条任务链中。如果单项成绩相近、组合成绩分化，就有理由回看任务中哪次状态变化被忽略，或哪次失败没有触发恢复。

### 下一步读哪里

先查 L1 如何让任务突出一项能力，以及 L2 如何判定中间步骤和最终成功。再核查人与模型获得的观测和动作权限是否一致，以及失败类别如何从轨迹中标注。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/RoboDeliberator Benchmarking Agentic Cognitive Capabilities in Interactive Embod.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

In embodied tasks, agents must link what they observe, what they remember, how they act, and when they verify. Yet overall task success alone cannot show whether a failure comes from basic interaction, one weak capability, or poor coordination across steps. We introduce RoboDeliberator, a benchmark of 240 interactive tasks for a humanoid robot in BEHAVIOR-based simulation that tests both individual capabilities and their coordination. It evaluates four agentic cognitive capabilities: active information acquisition, memory, physical reasoning, and verification and recovery. Its three-level hierarchy spans L0 basic interactions, L1 controlled tasks each emphasizing one capability, and L2 tasks requiring coordinated execution across interdependent steps. Agents rely on egocentric vision and execution feedback without privileged simulator state and act through a shared mid-level action interface that abstracts motor control while preserving task-level decisions. We evaluate 24 agent configurations spanning general-purpose multimodal models and embodied foundation models, with human reference scores on the same tasks. Results reveal distinct L1 capability profiles even among systems with similar average scores. On L1, the leading configuration, GPT-6 Astra with Codex, matches the human average of 85.0%. On the 20 L2 tasks, it achieves 60.0% success, compared with 93.3% for human participants. Analysis of execution trajectories reveals that agents often repeat blocked actions, misidentify targets, and fail to verify task completion. All code will be publicly released.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.10561v1
- Authors: Yuanshuai Li, Yuping Yan, Jiaqi Gu, Yujing Lou, Lubin Fan, Yaochu Jin
- Published: 2026-12-07T07:58:36Z
- Age days: 1

</details>
