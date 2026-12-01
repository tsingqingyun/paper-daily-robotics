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
url: "https://arxiv.org/abs/2611.40282v1"
published: "2026-11-30T02:15:04Z"
age_days: 1
score: 31
created: 2026-12-01
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations

> [!summary] 这篇论文到底做了什么（基于摘要）
> WorldAug 把一条确认能执行的示范变成可重复的真机采集流程。一台机器人改变做法并复位目标，另一台布置场景，每次都重新记录图像和实际动作。

## 问题

抓放策略要在目标换位置、桌面多出杂物或光照变化时继续工作。靠人逐种布置和示范费工，而增强数据还得保证画面里的变化和动作对得上。例如目标移远后，原来的抓取动作可能够不到它。

### 用一个例子理解

理解用例（非论文实验）：输入是一条把方块放进托盘的成功示范。负责布置的机器人把空杯移到方块旁，执行机器人在设定范围内改变接近路线，完成抓放并复位方块。输出是一段录像和与之对应的控制记录，可作为新的训练样本。

## 创新点或方法

以往靠人工补拍覆盖变化。WorldAug 复用已编写的任务结构，由 Doer 在受控扰动下执行并复位目标，由 Randomizer 在两轮之间添加或移动实物。原型搭配固定底座的 Trossen WidowX 和移动操作机器人 Stretch 3，可改变目标摆位、干扰物、照明和抓取前的接近方式。采回的观测与动作出自同一次交互，可用于微调 π₀.₅ 或从头训练 MT-ACT。摘要未交代策略推理时的输入和控制频率。

### 方法如何工作

1. 从已验证的种子示范复用任务结构，使每轮采集保持同一个抓放目标。
2. 在两轮之间搬动实物，再让执行机器人带着受控扰动完成任务，使数据包含不同的场景和动作。
3. 同步记录实际观测和动作并复位目标，为策略训练提供配对轨迹，也让采集能继续。

### 必要术语

- 种子示范：一条确认可执行的任务演示；本文从中复用任务结构。
- 受控扰动：在设定范围内改变执行方式或条件；本文用它采集不同观测下对应的实际动作。

## 证据

摘要中的真机抓放研究覆盖 8 个目标物体，8 条种子示范生成 480 条额外轨迹。对比 16 条人工示范的基线，π₀.₅ 的成功率在目标位置变化时从 8.33% 升至 95.83%，有 11 个干扰物时从 4.17% 升至 66.67%。在目标位置变化时，MT-ACT 的无干扰成功率从 0.00% 升至 45.83%，有 11 个干扰物时从 0.00% 升至 29.17%。这说明该采集方案在所测抓放条件下能给两种训练方式提供有用数据。

## 局限

摘要没有给出作者对复位可靠性或适用任务范围的判断。我会查等量人工数据的对照，因为现有比较同时改变了数据量和采集方式，难以估计受控随机化单独贡献了多少。

- **判断**：值得读到扰动设定、复位和失败处理，复用成本主要取决于这三处。

## 研究关联

如果任务可以复位，且变化能用少数可控因素描述，可以先把示范改造成可反复运行的采集流程。这样每次更改摆位后，机械臂走过的新轨迹会自然和新画面配对。

### 下一步读哪里

先查种子示范如何变成可重复执行的任务，以及执行或复位失败时如何计入采集成本。再查测试摆位与采集范围的关系，以及是否有等量数据对照。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/WorldAug Augmenting Robot Demonstrations through Physical-World Randomization an.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter. Collecting this variation manually is labor-intensive, while augmentation must preserve consistency between observations and executable actions. We present WorldAug, a system that turns a verified seed demonstration into a repeatable physical data-generation process. For each task variant, the system reuses the authored task structure: a Doer robot executes the task with controlled perturbations and resets the target, while a Randomizer robot adds and relocates physical objects between episodes. Each additional episode records observations and actions from the same physical interaction. Our prototype pairs a fixed-base Trossen WidowX arm with a Stretch 3 mobile manipulator and supports variation in target placement, distractors, illumination, and pre-grasp approaches. In a pick-and-place study with eight target objects, eight seed demonstrations produce 480 additional physical episodes. Fine-tuning $π_{0.5}$, a vision-language-action (VLA) model, on the generated dataset increases success from 8.33% to 95.83% under target-position variation and from 4.17% to 66.67% with 11 distractors, compared with a 16-demonstration manual baseline. MT-ACT, a policy trained from scratch, also benefits from the generated data. With varied target positions, its success rate increases from 0.00% to 45.83% without distractors and from 0.00% to 29.17% with 11 distractors.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.40282v1
- Authors: Imran Kabir, Yaoyu He, Md Alimoor Reza, Syed M. Billah
- Published: 2026-11-30T02:15:04Z
- Age days: 1

</details>
