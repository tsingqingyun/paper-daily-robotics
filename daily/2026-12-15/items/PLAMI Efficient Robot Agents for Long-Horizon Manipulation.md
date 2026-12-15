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
url: "https://arxiv.org/abs/2612.19034v1"
published: "2026-12-11T18:59:41Z"
age_days: 3
score: 35
created: 2026-12-15
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA"]
---

# PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> PLAMI 让一个通用智能体负责拆任务、看进度和处理失败，平时把动作交给冻结的 VLA。只有发现执行出了问题，它才决定让策略重试，还是亲自做局部修正。

## 问题

长任务里，一个小失误就可能让后续动作全部失去前提。VLA 执行动作较高效，却不擅长长程推理和失败恢复。通用智能体能分析意外，但直接控制机器人会产生很高的推理开销。难点在于让智能体及时看出执行偏差，并判断什么时候值得接管。

### 用一个例子理解

理解用例（非论文实验）：任务是把杯子放进抽屉再关上。VLA 拉开抽屉后，视觉摘要显示开口仍太窄。智能体先直接控制把手再往外拉一段，随后把放杯和关抽屉交还给 VLA。

## 创新点或方法

PLAMI 保持 VLA 参数不变，把协调工作放到推理阶段。智能体先规划子任务，再把执行交给 VLA。系统将执行过程整理成结构化报告和精简的视觉摘要，供智能体判断进度、诊断失败。如果原策略还有机会完成，就安排重试。如果需要改变局部动作，就直接控制机器人修正。所有判断只使用机器人自己能获得的信息，环境不会额外告诉它任务是否成功。摘要没有说明报告字段、视觉采样规则或智能体是否另行训练。

### 方法如何工作

1. 智能体把长指令拆成可执行的子任务，使 VLA 每次只需处理当前目标。
2. 冻结的 VLA 执行子任务，系统收集机器人可获得的执行信息，为判断进度提供依据。
3. 把执行记录和视觉观察整理为报告与摘要，让智能体判断能否继续下一步。
4. 发现失败时选择重试或直接修正，解决局部问题后继续推进任务，减少全程直接控制的开销。

### 必要术语

- 冻结的 VLA：参数保持不变的视觉语言动作策略。PLAMI 调用它已有的动作技能。
- 执行反馈：反映机器人刚才做了什么、场景发生了什么变化的信息。智能体据此判断进度和失败原因。
- 特权信息：环境内部知道、机器人自身无法直接获得的状态或成功标记。PLAMI 做决策时不依赖这些信息。

## 证据

摘要报告，作者在 RoboCasa365、RoboVoLo 和真实 UR5 机器人上评估，长任务的收益尤其明显。在 RoboCasa365 上，相比只配备基础观察和控制工具的智能体，PLAMI 的任务成功率提高 16.7 个百分点，推理成本降至约 1/3.6。消融支持执行反馈有助于监控和选择性干预。摘要未列出另外两个环境的具体结果，也未说明推理成本按调用、算力还是费用计算。

## 局限

我会重点检查智能体误判成功的频率。只靠机器人可见信息时，遮挡可能让失败看起来像成功。摘要中的成本数字也不能直接换算成真机完成任务所需的时间。

- **判断**：值得精读执行报告和干预案例，尤其要看哪些反馈会改变智能体的下一步决定，这比只看总成功率更能指导复用。

## 研究关联

如果已有动作策略能可靠完成常见技能，可以优先改进它向上层报告执行情况的方式。一个实用的设计标准是，反馈能否帮助上层区分“再试一次就有机会”和“必须先改变当前状态”这两种失败。

### 下一步读哪里

先看报告保留了哪些动作和视觉信息，再找重试、直接修正与误判的案例。对照消融时，核查移除报告或干预能力后，成功率、智能体调用量和实际耗时分别怎样变化。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/PLAMI Efficient Robot Agents for Long-Horizon Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual summaries to assess progress and diagnose failures. When execution fails, the agent decides whether to retry the policy or make targeted corrections through direct control. This enables our approach to exploit efficient learned motor skills while selectively engaging more costly agent-driven manipulation. All decisions rely solely on robot-accessible information, without privileged environment state or task success signals. We evaluate PLAMI on RoboCasa365, RoboVoLo, and a real UR5 robot. Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools. Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.19034v1
- Authors: Sara Pieri, Paul Pacaud, Josef Sivic, Shizhe Chen, Cordelia Schmid
- Published: 2026-12-11T18:59:41Z
- Age days: 3

</details>
