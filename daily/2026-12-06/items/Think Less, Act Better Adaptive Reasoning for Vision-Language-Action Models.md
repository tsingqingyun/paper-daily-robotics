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
url: "https://arxiv.org/abs/2612.05733v1"
published: "2026-12-03T14:01:56Z"
age_days: 2
score: 42
created: 2026-12-06
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> AWARE 让机器人按当前控制状态决定该不该推理、推理什么、写多少。它用原策略自己的动作预测筛出仍能预测动作的短推理，再把这种写法学进策略。

## 问题

机器人要在操纵过程中反复把视觉和语言输入变成动作。带推理的策略通常每个控制步都先生成一段长而结构化的说明，再输出动作。一些推理项只在特定阶段有用，每步照写都会增加推理延迟。

### 用一个例子理解

理解用例（非论文实验）：输入是“把积木放入盒中”和当前画面。靠近积木时，策略可以保留指向抓取位置的推理，输出靠近动作。夹稳后，推理可以改为关注盒口位置，输出搬运动作。两个阶段依赖的信息不同，短推理也随之更换内容。

## 创新点或方法

原策略每步先写完整推理。AWARE 在离线训练时拿原策略的动作预测当参照，从完整推理中找出更短、仍能预测原动作的版本，再用自蒸馏教策略生成这些短版本，同时保留原动作行为。部署时，由学过的策略随当前状态调整推理的内容和长度，再预测动作。摘要未说明短版本如何构造、动作预测差多少才算可接受，以及何时可以完全跳过推理。

### 方法如何工作

1. 让完整推理策略给出动作预测，建立压缩推理时要保留的行为参照。
2. 按能否预测原动作筛出较短的推理，得到适合各控制状态的训练目标。
3. 用筛出的推理做自蒸馏并保留动作行为，让部署时的策略直接生成适量推理并输出动作。

### 必要术语

- 推理单元：结构化推理里可单独计数的一项；本文用生成项数衡量推理量。
- 自蒸馏：用模型自身的输出构造训练目标；本文据此学习短推理，同时保留原动作行为。

## 证据

摘要报告，在仿真基准上，与完整推理策略 Full-Reasoning 相比，生成的推理单元最多减少 30%，在真实 WidowX 机器人上减少 40.85%，任务成功率相近。另一项干预把内容本身正确的推理挪到错误的操纵阶段，成功率由 88% 降到 46%。这支持在该干预设置下，推理与阶段的匹配会影响控制。摘要未给出仿真基准名、干预是在仿真还是真机上做的，也未报告端到端延迟。

## 局限

我的首要核查项是推理单元减少后，控制周期到底缩短多少。还要看筛选是否保留了对遮挡、抓偏等低频状态有用的线索。错阶段干预确认了时机在该设置下有作用，每一类推理单元各自的作用仍需核查。

- **判断**：值得读到短推理的筛选规则和错阶段干预设计，这两处决定方法能否复用，也决定因果结论能说到哪一步。

## 研究关联

可以用动作是否仍可预测来判断一段推理能否省掉。已有完整推理策略时，值得用这个标准找出在哪些控制状态下可以少写，以及哪些信息一旦省掉就会改变动作。

### 下一步读哪里

先找动作保持的判据，核查它比较单步动作、动作块还是动作分布。再看错阶段干预如何选择和替换推理，以及耗时是否包含视觉编码、推理生成和动作解码。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：42
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Think Less, Act Better Adaptive Reasoning for Vision-Language-Action Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot chain-of-thought (CoT) reasoning can improve the performance and generalization of Vision-Language-Action (VLA) policies by generating intermediate reasoning before predicting actions. However, embodied CoT policies typically produce long, structured reasoning traces at every control step, substantially increasing inference latency even when many reasoning primitives are not relevant to the current state. To this end, we propose a novel offline approach for adaptive embodied reasoning that teaches a VLA when to reason, what to reason about and how much reasoning to generate at each control step. Starting from a full-reasoning policy, we use its own action predictions to identify compact, action-predictive reasoning traces and learn them through self-distillation while preserving action behavior. Extensive experiments across simulated benchmarks and real-world manipulation show that AWARE reduces generated reasoning primitives by up to 30% in simulation and by 40.85% on a real-world WidowX robot, while maintaining task success comparable to Full-Reasoning. We further find that its reasoning changes systematically across manipulation phases, adapting both how much it reasons and what it reasons about to the current control state. Finally, causal interventions demonstrate that this reasoning directly affects control: using otherwise correct reasoning at the wrong manipulation phase drops task success from 88% to 46%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05733v1
- Authors: Simon Sukup, Albert Wilcox, Giuliano Albanese, Carl Brander, Isar Meijer, Reuben Tan, Marc Pollefeys, Oier Mees
- Published: 2026-12-03T14:01:56Z
- Age days: 2

</details>
