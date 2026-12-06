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
url: "https://arxiv.org/abs/2612.06043v1"
published: "2026-12-03T16:43:12Z"
age_days: 2
score: 40
created: 2026-12-06
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks

> [!summary] 这篇论文到底做了什么（基于摘要）
> 给 DemoPrior 一段新任务的示范视频，它先把示范里的对象关系和运动方式变成当前场景中的初步动作。机器人边看边修正这些动作，执行新任务时无需为该任务更新策略。

## 问题

一次示范要让机器人看懂操作涉及哪些对象、对象怎样互动，以及这套动作在新摆位下怎么走。摘要指出，有些适配方法仍受训练过的任务和变化范围限制，有些只把示范用作较弱的条件输入或初始轨迹，难以充分利用视频里具体的操作关系。

### 用一个例子理解

理解用例（非论文实验）：输入是一段人把环套到立柱上的视频，以及立柱已经换了位置的机器人画面。系统从示范中识别环和柱，提取先对准柱顶再下移的关系，把它迁移到当前柱的位置，输出一串动作建议。机器人看到环偏离柱心后，可以修正后续下移动作。

## 创新点或方法

DemoPrior 从视频提取两类线索：语义线索确定涉及哪些对象和交互，任务相对空间线索描述动作在这些对象周围如何展开。它把两类线索迁移到机器人当前看到的场景，再转换成动作空间里的初步建议。训练时，基于流的 VLA 学习结合闭环观测修正建议。测试时，一段视频就可提供任务线索，策略用执行中的新观测调动作，模型参数保持固定。摘要未说明对象对应和空间迁移的具体算法。

### 方法如何工作

1. 从示范视频找出参与交互的对象和相对运动，得到可迁移的任务线索。
2. 把这些线索对应到当前画面里的对象及其位置，生成适用于当前摆位的动作先验。
3. 让学过修正动作的策略结合执行中的新观测调整先验，输出机器人实际执行的动作。

### 必要术语

- 任务相对空间结构：围绕任务对象描述运动如何展开；本文借它把示范动作迁移到新的摆位。
- 动作先验：控制策略开始修正前的动作建议；本文从示范视频中构造这份建议。
- 闭环：执行后再观察，并据此修正后续动作；本文用它让实际控制跟随现场变化。

## 证据

摘要报告，在未见任务评估中，DemoPrior 改善了基于示范的任务执行。真机实验使用来自真实机器人、人类、AI 生成和仿真的示范视频，未见任务平均成功率至少为 40%。摘要未说明这个下限对应各视频来源还是汇总结果，也未给出具名对照、任务数或各来源的成功率。实验涉及真机执行，仿真在这里也是示范视频的一种来源。

## 局限

我的首要核查项是对象对应出错时，闭环策略能修到什么程度。动作偏一点或许能靠新观测校正，认错了要操作的对象则可能需要重新解释示范。摘要给出的平均成功率无法区分这些失败来源。

- **判断**：值得读到视频线索如何变成动作先验，再看去掉语义或空间线索的对比，因为这决定视频究竟给控制器提供了什么。

## 研究关联

如果任务主要由对象之间的相对位置和接触顺序决定，就可以先从示范提取这些关系，再交给控制策略根据当前场景落实。这样能把视频里可迁移的操作关系和某次拍摄时的绝对坐标分开处理。

### 下一步读哪里

先查视频与当前场景如何建立对象对应，以及空间关系用什么坐标表达。再查不同示范来源是否用同一组任务评估，以及对比策略能否使用同样的视频和在线观测。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/DemoPrior Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

We propose DemoPrior, a one-shot video-to-action approach that learns a vision-language-action (VLA) policy to imitate unseen manipulation tasks from a single demonstration video. Existing approaches either learn adaptation mechanisms whose generalization remains tied to the tasks and variations covered during training, or use a test-time demonstration mainly as a weak conditioning signal or trajectory initialization. We instead learn a transferable demo-to-action policy that generalizes to unseen tasks from a single demonstration. Our key insight is that a demonstration provides two complementary forms of task information: semantic structure specifying what entities and interactions matter, and task-relative spatial structure specifying how the behavior should unfold in space. DemoPrior extracts these semantic and spatial cues from the video, transfers them to the current scene, and maps them into an action-space prior. A flow-based VLA is trained to refine this prior using closed-loop observations, learning to imitate the demonstrated behavior rather than generating actions from scratch for an unseen task. At test time, a single demonstration can therefore guide an unseen manipulation task without any task-specific policy update. Across our unseen-task evaluations, DemoPrior substantially improves demonstration-based task execution. In real-world experiments, DemoPrior achieves at least 40% average success on unseen tasks using demonstration videos from real robots, humans, AI generation, and simulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06043v1
- Authors: Minghao Liu, Xueyi Zhang, Hrishika Bista, Kai Wang, Tianyi Wang, Jielong Cheng, Lei Li, Xun Zhao
- Published: 2026-12-03T16:43:12Z
- Age days: 2

</details>
