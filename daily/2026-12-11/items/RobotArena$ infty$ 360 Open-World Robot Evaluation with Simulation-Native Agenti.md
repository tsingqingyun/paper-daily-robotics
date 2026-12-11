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
url: "https://arxiv.org/abs/2612.15479"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 37
created: 2026-12-11
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring

> [!summary] 这篇论文到底做了什么（基于摘要）
> RobotArena∞ 360 用一张真实操作场景照片构建可交互的三维仿真，再让编码智能体把任务描述写成读取物理状态的评分程序。机器人做完后，程序能判断它是否成功，也能指出它做到哪一步。

## 问题

真实机器人评测贵，同一场景也难以反复复现。换成仿真，每项任务仍要搭环境、写评分器。让视觉语言模型看回放视频可以减少手写规则，但视频只给模型看得见的信号，而且每次判分都需要模型推理。最终成败还会把刚抓到物体和已经把物体送到目标旁的两次失败记成同一结果。

### 用一个例子理解

理解用例（非论文实验）：输入一张桌面照片和“把杯子放进托盘”的指令。重建后的仿真供策略观察和操作，评分程序分别检查杯子是否离桌、是否进入托盘、释放后是否留在里面。杯子落在托盘边时，输出可以同时显示任务失败和已达到的阶段。

## 创新点或方法

先用生成式高斯重建从单图恢复场景外观，再用度量对齐和考虑碰撞的几何，把它变成能用于物理交互的仿真场景。仿真能生成腕部等新视角，并向评分器提供物理状态。编码智能体在评测准备阶段把自然语言目标拆成物理里程碑，写成确定性程序。正式评测时，策略运行，评分程序读取状态，无需再调用模型来判分。摘要未说明被测策略是否在这些场景中重新训练，也未交代里程碑程序如何验收。

### 方法如何工作

1. 从一张真实照片重建场景外观，并对齐尺寸，为相机观察和物理操作建立共同坐标。
2. 补足用于碰撞的几何，得到策略可以在不同视角中观察、可以实际交互的仿真环境。
3. 用编码智能体把任务目标转换成检查物理状态的程序，让每个阶段都有可重复的判定依据。
4. 运行策略并执行评分程序，输出任务成败和进度，区分停在不同阶段的尝试。

### 必要术语

- 度量对齐：把重建对到实际物理尺度；让操作距离和物体尺寸有可用的单位。
- 特权物理状态：仿真器内部掌握的位置等信息；评分程序用它判断进度，即使策略的相机画面没有直接显示这些量。
- 物理里程碑：能用物理状态判断的中间目标；用于区分同为失败的回合。

## 证据

摘要报告从 DROID 构建了 20 个仿真环境，并评测了 6 种架构不同的策略。连续进度揭示了二元成功率掩盖的表现差异，智能体生成的评分器也比基于视觉语言模型的评分更贴近人工判断。摘要未给出任务清单、进度差异幅度或人工一致性的统计口径。这些结果支持在所测仿真中做更细的诊断，距离用仿真成绩预测真机排名还有待检验。

## 局限

作者点出了阴影、控制器动态和推理延迟造成的仿真评估偏差。我会核查换成实际腕部视角和真机控制时，策略排名是否仍能保持，以及自动生成的里程碑会不会给看似接近目标、实则偏离意图的动作加分。

- **判断**：值得细读状态如何映射到里程碑，以及仿真偏差如何影响策略比较，这两处决定进度分能否用来定位失败。

## 研究关联

如果两种策略的成功率相近，先看它们停在什么阶段，再决定改哪里。一种可能反复漏抓，另一种已经拿稳物体却放不准。同一个失败计数会导向两种完全不同的修正，前提是仿真状态能可靠地区分这些阶段。

### 下一步读哪里

先找同一任务的自然语言目标、生成程序和人工判分依据，核查各阶段怎样汇总成进度分。再看仿真偏差是通过配对试验量化，还是通过个案定位。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：37
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/RobotArena$ infty$ 360 Open-World Robot Evaluation with Simulation-Native Agenti.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.15479v1 Announce Type: new Abstract: Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies. Given a single image of a real manipulation environment, RobotArena$\infty$ 360 constructs a fully 3D interactive digital twin by combining generative Gaussian reconstruction with metric alignment and collision-aware geometry, supporting arbitrary camera viewpoints including wrist cameras and exposing privileged physical state for evaluation. RobotArena$\infty$ 360 further introduces agentic scoring: rather than using foundation models to evaluate rollout videos directly, we harness a coding agent to translate natural-language tasks into deterministic programs over simulator state. These programs decompose tasks into interpretable physical milestones and measure both binary success and continuous progress without model inference at evaluation time. We instantiate 20 environments from DROID and benchmark six state-of-the-art policies spanning diverse architectures. Our experiments uncover substantial performance differences obscured by binary success alone and show that agent-generated evaluators align more closely with human judgment than VLM-based scoring does. We also pinpoint key sources of simulation-evaluation mismatch, including shadows, controller dynamics, and inference latency. Together, RobotArena$\infty$ 360 turns existing robot datasets into programmable evaluation platforms even under limited camera views or lack of complete environment or object scans, while substantially reducing human effort and cost.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.15479
- Authors: Pang-Chi Lo, Kashu Yamazaki, Yash Jangir, Brian Yang, Yidi Zhang, Katerina Fragkiadaki
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
