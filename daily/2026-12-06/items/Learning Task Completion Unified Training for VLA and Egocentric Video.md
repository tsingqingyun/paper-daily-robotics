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
url: "https://arxiv.org/abs/2612.05789v1"
published: "2026-12-03T14:23:46Z"
age_days: 2
score: 35
created: 2026-12-06
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Learning Task Completion: Unified Training for VLA and Egocentric Video

> [!summary] 这篇论文到底做了什么（基于摘要）
> CREST 教机器人和在线视频模型区分“画面很像，但任务进度不同”的时刻。它把已验证的完成点变成停止标签，再训练记忆追踪有多少事件已经完成。

## 问题

机器人在完成最后一个子目标前后，可能都处于相近的位置。如果策略没分清哪一步已经做过，就会重复抓取，或差一步便停下。第一视角视频也有类似问题，某个动作看起来合理，但按当前进度其实还不该发生。

### 用一个例子理解

理解用例（非论文实验）：把三个零件依次装入槽位。机器人每装完一个都回到同一待机位，当前画面很相似。训练时，成功装完第二个和第三个对应不同进度，第三个完成后还有明确停止标签。运行时，策略根据记忆决定继续装还是停。

## 创新点或方法

动作对齐从已验证的完成轨迹中制作明确的停止目标，并构造更短的、带目标条件的训练前缀。事件监督用按事件分段的记忆和失败尝试作反例，在训练时让轻量探针读出截至当前累计完成的事件数。推理时移除探针，作者报告这一步对部署的主干和任务头增加零参数、零 FLOPs。摘要未说明完成点怎样验证，也未说明事件如何划段。

### 方法如何工作

1. 从已验证的完成轨迹构造停止目标和较短的带目标前缀，让动作训练提供何时结束的信号。
2. 按事件组织历史，并加入失败尝试作反例，给记忆提供区分尝试与完成的输入。
3. 训练期让探针读取截至当前的完成数，促使记忆保存能区分相似画面下不同进度的信息。
4. 部署时移除探针，由训练后的主干和任务头使用进度相关表示做动作或视频判断。

### 必要术语

- 视觉进度混淆：当前看起来相似，但已完成的步骤不同；这是两类任务共同面对的问题。
- 目标条件前缀：关联到指定目标的一段较短轨迹；本文用它构造与完成点对齐的动作监督。
- 事件探针：训练期从记忆读出完成事件数的小模块；本文用它提供进度监督，部署时移除。

## 证据

摘要报告覆盖四种机器人记忆主干、三轮预训练 VLA 适配，以及 CaptainCook4D 和 HoloAssist 两个第一视角视频错误检测基准。报告的改善包括操作成功、长程视频排序、概率校准和非计数空间任务。摘要未给具体分数、各项对照或波动范围，也未把机器人评测明确分为仿真和真机。

## 局限

累计完成数相同的两段历史仍可能有不同的执行顺序。我会核查视频收益是否覆盖这种错序，也会看失败重试时系统如何判定一次事件确实完成。摘要报告的整体收益仍需结合消融判断各设计的贡献。

- **判断**：值得读到完成标签的生成规则和错序实验，因为这两处决定方案需要什么数据、又能分辨哪类进度错误。

## 研究关联

如果策略常在最后一步多做一次或少做一次，可以检查训练数据是否明确示范了何时该停，也可以检查记忆是否能读出已完成的步骤。只看全程动作误差，很容易把末尾的错误淹没在大量正常动作里。

### 下一步读哪里

先查验证完成点所需的标注或传感器条件，以及短前缀怎样与目标对齐。再看动作对齐与事件监督的消融，重点检查重复操作、提前停止和顺序错误是否分别计分。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Learning Task Completion Unified Training for VLA and Egocentric Video.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) policies and streaming egocentric video models must track task progress when recurring visual scenes correspond to different stages of completion. Under this visual-progress aliasing, robotic policies often grasp again after finishing every subgoal (over-acting) or halt one step short (premature stopping), while online video models miss sequential order errors. To address both failure modes, we propose CREST (Completion-Guided Representation and Event Supervision for Training), a unified training framework built on two core designs. First, Completion-Aligned Action Supervision (Action Alignment) turns verified training completions into explicit stopping targets and shorter goal-conditioned prefixes. Second, Event-Progress Memory Supervision (Event Supervision) trains causal memory on cumulative completed event counts via a lightweight training-only Event Probe alongside failed-attempt counterexamples and our Event-Segmented Memory (ESM). Removing the Event Probe after training adds zero inference parameters and zero floating-point operations (FLOPs) to the deployed backbone and task head. Across four robotic memory backbones, three rounds of pretrained VLA adaptation, and two egocentric mistake-detection benchmarks spanning CaptainCook4D and HoloAssist, CREST improves manipulation success, long-horizon video ranking, probability calibration, and non-counting spatial tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05789v1
- Authors: Binjie Zhang, Mike Zheng Shou
- Published: 2026-12-03T14:23:46Z
- Age days: 2

</details>
