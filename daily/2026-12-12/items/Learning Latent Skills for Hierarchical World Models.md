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
url: "https://arxiv.org/abs/2612.16244v1"
published: "2026-12-10T07:06:31Z"
age_days: 1
score: 34
created: 2026-12-12
concepts: ["世界模型"]
---

# Learning Latent Skills for Hierarchical World Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> WISH 从没有动作标签的操作视频里找出能跨多步复用的技能，让一句任务指令先决定做哪段事，再由这段技能引导后续视频生成。它训练一条从视频推断技能的路径和一条从指令选择技能的路径，让两者用同一套技能表征。

## 问题

从视频学出的潜在动作通常描述相邻画面之间发生了什么，一句任务指令往往覆盖更长的过程。例如，打开抽屉会跨过接近、抓住和拉动等变化，而且完成时间不固定。摘要指出，已有做法往往依赖动作标签，或学到的技能没有同时与语言目标和局部动作变化建立联系。

### 用一个例子理解

理解用例（非论文实验）：给模型多段打开抽屉的视频和对应指令，视频中的拉动有快有慢。训练时，视频侧从连续局部变化中学习把拉动表示为可能跨越不同帧数的一段技能，指令侧学习选出相应表征。生成时给出打开抽屉的指令，技能引导模型推演接下来的局部变化，输出抽屉逐渐打开的视频。

## 创新点或方法

训练时，自下而上的编码器读取从视频提取的潜在动作序列，从中识别技能并学习变长分段。自上而下的策略读取指令，两条路径通过对齐共同学习技能表征。生成时，由指令条件策略引导技能，再通过潜在动作世界模型生成受技能控制的视频。摘要只说明了这条层级关系，未交代潜在动作如何提取、片段边界怎样训练，以及生成时如何决定技能何时结束。

### 方法如何工作

1. 从没有动作标签的视频提取潜在动作，把邻近画面的变化整理成可供进一步编码的序列。
2. 由视频侧编码器从序列中学习技能和变长边界，让一次操作可以跨越不同数量的局部变化。
3. 把视频侧得到的技能与指令侧策略对齐，让指令能选中从操作视频中学到的行为表征。
4. 生成时沿指令、技能、潜在动作的顺序控制世界模型，输出受这些条件约束的视频。

### 必要术语

- 潜在动作：从连续画面的变化中学出的内部表示；本文用它描述短时变化，再把变化组成技能段。
- 潜在技能：跨越多个局部变化的内部行为表示；本文把它用作指令与视频生成之间的一层控制。
- 变长分段：让不同片段覆盖不同数量的时间步；本文借此让技能的持续时间随操作过程变化。

## 证据

摘要报告在人类和机器人操作数据上观察到三类结果：可以通过技能和语言控制视频生成，人类到机器人视频迁移有所改善，在留出数据集上得到更强的下游策略。摘要未给出数据集名称、对比方法、执行环境、指标定义或数值，因此只能确认作者报告了这些评估方向。视频迁移和下游策略也属于两类证据，摘要不足以比较两者的提升幅度。

## 局限

摘要未明确列出方法局限。我最想核查的是，学到的边界是否随操作阶段变化，还是主要跟着画面变化幅度走。摘要也未交代下游策略在仿真还是真机中评测，更无法判断改善来自技能分段、语言对齐，还是其余训练设置。

- **判断**：值得先读技能对齐和边界学习的细节，再看下游消融。摘要里的定性结果还不足以判断变长分段本身贡献了多少。

## 研究关联

如果同一个动作意图常因物体位置、操作者或节奏变化而占用不同帧数，可以尝试先学可变长度的技能段，再用指令来选技能。这使人可以独立检查模型是否选对了要做的事，以及是否生成了适合当前场景的具体变化。

### 下一步读哪里

先核查两条路径用什么信号对齐、变长边界靠什么学出来。再查固定长度分段或省去语言对齐的对照是否存在，以及下游策略究竟使用了生成视频、技能表征，还是其他模型输出。

- **概念**：世界模型
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/Learning Latent Skills for Hierarchical World Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Skills provide reusable behavioral templates that humans draw on to guide their behavior while adapting their movements to different contexts. Learning such skills from videos without action labels remains challenging because latent actions capture local visual transitions, while task instructions describe goals over longer time horizons. Existing approaches often require action labels or learn skills without jointly grounding them in language and action dynamics. We introduce a latent skill model that aligns a bottom-up encoder of video-derived latent action sequences with a top-down policy conditioned on instructions. This alignment jointly learns instruction-aligned latent skills and variable-length segmentation. We integrate the learned policy with a latent action world model to build $\textbf{WISH}$, a hierarchical $\textbf{W}$orld model with $\textbf{I}$nstruction-aligned latent $\textbf{S}$kills for $\textbf{H}$ierarchical generation of videos through instructions, skills, and latent actions. Experiments on human and robot manipulation datasets show that $\textbf{WISH}$ enables skill-controlled and language-conditioned generation, improves human-to-robot video transfer, and yields stronger downstream policies on held-out datasets. These results suggest that latent skills bridge language and detailed dynamics, enabling temporally extended, transferable control of world-model generation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16244v1
- Authors: Muyang Lyu, Tianqiu Zhang, Fang Fang, Si Wu
- Published: 2026-12-10T07:06:31Z
- Age days: 1

</details>
