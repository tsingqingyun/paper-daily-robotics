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
url: "https://arxiv.org/abs/2612.05635v1"
published: "2026-12-03T13:04:10Z"
age_days: 3
score: 29
created: 2026-12-07
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements

> [!summary] 这篇论文到底做了什么（基于摘要）
> DEMAND 用示范在接触开始附近覆盖了哪些状态，预测模仿策略能否走完两次接触之间的运动。它把预测换成采集计划，给出达到目标成功率所需的数据量，并指出哪些接触前状态值得补。

## 问题

学习装配等技能时，采多少示范往往要靠反复采集、训练和跑测试来决定，排查失败时又容易盯着抓取或插入的接触瞬间。作者在仿真里看到，大部分失败轨迹结束于两次接触之间的自由运动。论文给出的解释是，接触约束有时能减小偏差，自由运动中的偏差则需要策略自己纠正，而示范数量未必反映它见过哪些偏差。

### 用一个例子理解

理解用例（非论文实验）。输入是一批把插销移到孔前并插入的示范，以及目标成功率。系统按接触事件切分轨迹，检查插销接近孔口时的状态有没有相近示范。若已有轨迹大多从正中接近，侧向偏移的接近状态覆盖较少，输出的数据计划就把这类接触前状态列为补采重点，并估计达到目标所需的数据量。

## 创新点或方法

DEMAND 先用接触事件切分任务，再在每个接触起始处用最近邻度量示范覆盖。它用从数据得到的熟悉度关系，把覆盖程度换算成成功预测，然后根据目标成功率估计需要多少数据，并把注意力放到接触前的帧。这个预测在目标策略训练前使用。摘要未说明最近邻状态包含哪些量、关系如何拟合，或各段预测怎样合成整项任务的成功率。

### 方法如何工作

1. 按接触事件给示范轨迹分段，让每次接近下一处接触的运动可以单独检查。
2. 在各接触起始处用最近邻度量示范覆盖，找出观测中缺少相似示范的位置。
3. 用经验拟合的熟悉度关系把覆盖换成成功预测，使策略训练前就能估计数据是否足够。
4. 根据目标成功率换算需要的数据量，并把补采重点放到覆盖不足的接触前状态。

### 必要术语

- 自由空间段：两次接触之间、缺少接触约束的一段运动；本文在这些段观察到大量失败结束。
- 最近邻覆盖：用最相近的示范衡量某个状态有多熟悉；本文在接触起始处计算它。
- Spearman 相关：衡量两种排序有多一致；本文用它比较成功预测和示范数量对策略能力的排序。

## 证据

以下数字均来自摘要。仿真分析涵盖 784 个策略、3 种模仿学习器和 5 种 VLA 模型。在最大数据量下，74–95% 的失败轨迹在自由空间段结束，这个现象在 4 种扰动下仍存在。去掉接触前帧和去掉接触帧的成功率分别为 28.7% 和 36.2%。预测比示范数量更能排序能力，留出任务族的 Spearman 相关为 0.84 对 0.35，新任务族为 0.79 对 0.28。用 200 条示范时，提高接触前帧权重得到 41.1% 成功率，提高接触帧权重得到 34.3%。在已有训练网格上回放采集方案，预测起点与从小数据集逐轮翻倍达到相同目标，训练轮数少 53–54%，示范数量相近。

## 局限

失败结束的位置可能晚于最早的偏差。排序相关性支持覆盖度作为预测信号，删帧和加权对照则检验改变训练数据后成功率如何变化。作者给出的采集轮数来自已有训练网格的回放。我会核查真机接触检测有噪声时，覆盖估计和绝对成功率预测是否仍然稳定。

- **判断**：值得读到覆盖度定义和采集回放协议，因为决定这个工具能否迁移的是状态距离怎样算，以及预测成功率怎样校准。

## 研究关联

同样数量的示范可能反复经过同一条接近路径。若技能常在接近物体或下一次接触前失败，可以先检查那些状态有没有示范覆盖，再决定补哪些轨迹。这样，数据预算可以围绕要弥补的状态缺口来分配。

### 下一步读哪里

先查接触起始如何检测、最近邻用哪些状态量，以及拟合熟悉度关系的数据来自哪里。再对照排序相关与绝对预测误差，最后核查回放中预测起点和逐轮翻倍使用了哪些相同的训练与评估条件。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：29
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/Imitation Policies Fail Between Contacts From Target Capability to Data Requirem.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Demonstrations are a major recurring cost of imitation learning, yet the data a manipulation skill needs is still found by trial, through repeated rounds of collection, training and evaluation that focus on contacts. We find that most failed rollouts of imitation policies terminate between contacts, not at them. Across 784 policies with 3 imitation learners and 5 vision-language-action models in simulation, 74-95% of failed rollouts at the largest data size terminate in the free-space segments between contacts, and the pattern persists under 4 perturbations. Contact constraints can attenuate deviations, whereas between contacts only the policy corrects them, and it does so reliably where demonstrations are dense. We therefore hypothesize that demonstration coverage at contact onsets, rather than the number of demonstrations, predicts whether the free-space segments of a task are traversed. We propose DEMAND, a framework that segments a task at contact events, measures the nearest-neighbor coverage of demonstrations at each onset and converts it into a success forecast through an empirical familiarity law. The forecast yields a data plan for a target: the amount of data it requires, with emphasis on the frames that precede contacts. Removing the frames that precede contacts lowered success more than removing the contact frames (28.7% against 36.2%). Forecasts made before training ranked capability better than data size (Spearman 0.84 against 0.35 on held-out families and 0.79 against 0.28 on new families). With 200 demonstrations, up-weighting the frames that precede contacts reached 41.1% success, against 34.3% for up-weighting the contacts. Replayed on existing training grids, starting at the forecast amount reached the same targets as doubling from a small dataset with 53-54% fewer training rounds and a similar number of demonstrations.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05635v1
- Authors: Jiaqian Zhu, Yang Zhang
- Published: 2026-12-03T13:04:10Z
- Age days: 3

</details>
