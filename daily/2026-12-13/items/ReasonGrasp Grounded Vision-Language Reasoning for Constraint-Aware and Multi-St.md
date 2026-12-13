---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: body-excerpts
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.16436v1"
published: "2026-12-10T09:39:17Z"
age_days: 2
score: 30
created: 2026-12-13
concepts: ["多模态基础模型", "具身智能评测与基准"]
---

# ReasonGrasp: Grounded Vision-Language Reasoning for Constraint-Aware and Multi-Stage Task-Oriented Grasping

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> ReasonGrasp 让机器人按接下来的用途选抓法，还能判断是否得先清障。几何模块先生成抓取候选，视觉语言模型看着叠在原图上的候选筛选，必要时再由稳定性模型排序。

## 问题

抓得住和抓得合适是两个要求。夹住手机镜头附近也许能把手机拿起来，却会妨碍拍照。直接让视觉语言模型给出夹爪姿态，又容易得到位置或接触条件不靠谱的答案。如果目标被挡住，单阶段系统还可能在本应先移开障碍时就停下 [S2](https://arxiv.org/html/2612.16436v1#S1.p1.1)[S6](https://arxiv.org/html/2612.16436v1#S1.p4.1)[S15](https://arxiv.org/html/2612.16436v1#S2.SS2.p4.1)[S27](https://arxiv.org/html/2612.16436v1#S4.T1.2)。

### 用一个例子理解

理解用例（非论文实验）。输入是一张工作台照片和指令“拿起标签打印机，别挡住出纸口”。系统分出机身并画出夹正面、夹侧面的候选，视觉语言模型淘汰挡住出纸口的抓法，再从剩余选项中挑一个预计夹得稳的姿态。

## 创新点或方法

旧做法往往把理解意图和估计抓取位置交给同一个模型。ReasonGrasp 在执行时先用一轮视觉语言模型判断图像和指令是否足够明确、是否需要前置操作，再让 Grounded SAM 隔离目标并由几何模块生成抓法。第二轮模型看到画在原图上的抓法后，逐项判断是否满足用途和约束。需要进一步区分稳定性时才调用 CNN 打分。所给节选未交代稳定性网络的训练数据，也未说明两轮视觉语言模型是否做过任务微调 [S16](https://arxiv.org/html/2612.16436v1#S3.p1.1) [S17](https://arxiv.org/html/2612.16436v1#S3.F2) [S18](https://arxiv.org/html/2612.16436v1#S3.I1.i3) [S19](https://arxiv.org/html/2612.16436v1#S3.SS3.p3.1)。

### 方法如何工作

1. 读 RGB 图像和文本指令，先判断目标是否明确、直接抓取是否可行，以便决定要不要先改变场景。
2. 按目标描述做开放词汇分割，再在目标区域生成几何候选，把模糊的抓取意图变成一组具体姿态。
3. 将候选叠到原图上，让第二轮模型逐项排除妨碍后续用途或违反约束的抓法。
4. 在需要区分物理稳定性时对保留候选打分，再由机器人执行选中的抓法。

### 必要术语

- 任务导向抓取：根据拿起来之后要做什么选抓法；本文以用途和约束筛选候选。
- 开放词汇分割：根据文字描述找出图像中的目标区域；本文用 Grounded SAM 缩小几何搜索范围。
- 可供性：物体的某个部位能支持哪种操作；本文据此判断抓取会不会妨碍后续任务。

## 证据

摘要报告 88 个离线实例和 124 次独立真机试验，平台是自建六自由度 Delta 并联机器人。标准抓取的感知与真机执行成功率为 90% 和 82%，带约束时为 87.5% 和 83.33%，需要前置操作时为 91.67% 和 75.00%。感知候选由专家评定，但节选未给全判据 [S28](https://arxiv.org/html/2612.16436v1#S4.SS4.p1.1)。标准场景选题对齐 FoundationGrasp [S22](https://arxiv.org/html/2612.16436v1#S4.I1.i1)，[S29](https://arxiv.org/html/2612.16436v1#S5.SS1.p4.1) 也提到逐阶段对照，但所给材料缺各架构的具体成绩和各类真机试验分母，因此能确认这套流程在所测任务上实际运行过，尚难量化候选叠图本身减少了多少错误。

## 局限

作者的局限段落未在节选中给出。判断部署能力时，我会先核查正确抓法没进入候选集时系统如何恢复，以及前置操作后是否重新感知和确认约束。真机成绩来自一套平台和所列场景，约束满足率还取决于试验如何定义和复现风险。

- **判断**：值得读到候选如何画进图里以及逐阶段消融，这才能判断它在降低定位错误、语义误判和执行失败上各做了什么。

## 研究关联

如果语言能说清该避开什么部位，而定位必须精确，可以把模型的输出改成对可检查候选的取舍。这样，失败后就能分别查几何模块有没有给出合适选项、语言模型有没有把它误删，以及夹取最终有没有滑落。

### 下一步读哪里

从 [S17](https://arxiv.org/html/2612.16436v1#S3.F2) [S18](https://arxiv.org/html/2612.16436v1#S3.I1.i3) [S19](https://arxiv.org/html/2612.16436v1#S3.SS3.p3.1) 找完整方法，核查候选标记、候选到机器人坐标的换算，以及何时触发稳定性排序。再对照 [S28](https://arxiv.org/html/2612.16436v1#S4.SS4.p1.1) [S29](https://arxiv.org/html/2612.16436v1#S5.SS1.p4.1) 找完整成功判据和三种架构的逐阶段数据，尤其看前置操作出错后如何计分。

- **概念**：多模态基础模型 具身智能评测与基准
- **筛选分数**：30
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.16436v1
- 获取时间：2026-12-13T00:13:27.497250+00:00
- [S1] [ReasonGrasp: Grounded Vision-Language Reasoning for Constraint-Aware and Multi-Stage Task-Oriented Grasping · 正文段落 1](https://arxiv.org/html/2612.16436v1#abstract1.1)
- [S2] [1 Introduction · 正文段落 2](https://arxiv.org/html/2612.16436v1#S1.p1.1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.16436v1#S1.F1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.16436v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.16436v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.16436v1#S1.p4.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.16436v1#S1.p6.1)
- [S8] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.16436v1#S1.p8.1)
- [S9] [2 Related Works · 正文段落 11](https://arxiv.org/html/2612.16436v1#S2.p1.1)
- [S10] [2.1 Task-Oriented Grasping · 正文段落 12](https://arxiv.org/html/2612.16436v1#S2.SS1.p1.1)
- [S11] [2.1 Task-Oriented Grasping · 正文段落 13](https://arxiv.org/html/2612.16436v1#S2.SS1.p2.1)
- [S12] [2.1 Task-Oriented Grasping · 正文段落 14](https://arxiv.org/html/2612.16436v1#S2.SS1.p3.1)
- [S13] [2.2 Foundation Models in Robotics · 正文段落 15](https://arxiv.org/html/2612.16436v1#S2.SS2.p1.1)
- [S14] [2.2 Foundation Models in Robotics · 正文段落 16](https://arxiv.org/html/2612.16436v1#S2.SS2.p2.1)
- [S15] [2.2 Foundation Models in Robotics · 正文段落 18](https://arxiv.org/html/2612.16436v1#S2.SS2.p4.1)
- [S16] [3 Methodology: Task-Oriented Semantic Reasoning Framework · 正文段落 19](https://arxiv.org/html/2612.16436v1#S3.p1.1)
- [S17] [3 Methodology: Task-Oriented Semantic Reasoning Framework · 正文段落 20](https://arxiv.org/html/2612.16436v1#S3.F2)
- [S18] [3.1 Stage 1: Scene Evaluation and Task Planning · 正文段落 24](https://arxiv.org/html/2612.16436v1#S3.I1.i3)
- [S19] [3.3 Stage 3: Semantic Gatekeeping and Strategy Formulation · 正文段落 32](https://arxiv.org/html/2612.16436v1#S3.SS3.p3.1)
- [S20] [4 Experimental Setup and Evaluation · 正文段落 38](https://arxiv.org/html/2612.16436v1#S4.p1.1)
- [S21] [4.2 Evaluation Dataset Generation · 正文段落 42](https://arxiv.org/html/2612.16436v1#S4.SS2.p1.1)
- [S22] [4.2 Evaluation Dataset Generation · 正文段落 43](https://arxiv.org/html/2612.16436v1#S4.I1.i1)
- [S23] [4.2 Evaluation Dataset Generation · 正文段落 44](https://arxiv.org/html/2612.16436v1#S4.I1.i2)
- [S24] [4.2 Evaluation Dataset Generation · 正文段落 45](https://arxiv.org/html/2612.16436v1#S4.I1.i3)
- [S25] [4.2 Evaluation Dataset Generation · 正文段落 46](https://arxiv.org/html/2612.16436v1#S4.SS2.p2.1)
- [S26] [4.2 Evaluation Dataset Generation · 正文段落 47](https://arxiv.org/html/2612.16436v1#S4.T1)
- [S27] [4.2 Evaluation Dataset Generation · 正文段落 48](https://arxiv.org/html/2612.16436v1#S4.T1.2)
- [S28] [4.4 Evaluation Metrics and Ablation Protocol · 正文段落 56](https://arxiv.org/html/2612.16436v1#S4.SS4.p1.1)
- [S29] [5.1 Checkpoint-Level Bottleneck and Ablation Analysis · 正文段落 82](https://arxiv.org/html/2612.16436v1#S5.SS1.p4.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/ReasonGrasp Grounded Vision-Language Reasoning for Constraint-Aware and Multi-St.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-Language Models (VLMs) offer advanced semantic reasoning for task-oriented robotic grasping but frequently fail in physical execution due to spatial and mechanical hallucinations. This paper introduces a hybrid reasoning framework that bridges high-level semantic logic with low-level geometric precision. The architecture operates across four sequential stages. First, a VLM evaluates scene feasibility and plans pre-grasp operations. Second, open-vocabulary segmentation models isolate the target and generate geometric grasp candidates. Third, the generated grasp candidates are overlaid on the scene image, grounding the second VLM's reasoning in physically instantiated grasp options and enabling it to select the most suitable candidate based on task requirements, safety constraints, and physical affordances. Finally, a convolutional neural network predicts the physical stability of the remaining candidates for stable execution. Evaluated on a custom 6-DOF Delta parallel robot platform across 88 offline instances and 124 independent physical trials, the framework achieves a 90% perception success rate and an 82% physical execution success rate on standard task-oriented grasping. In complex scenarios requiring constraint-aware reasoning and sequential pre-grasp operations, the system maintains perception success rates of 87.5% and 91.67%, respectively, alongside real-world grasp execution rates of 83.33% for constraint-aware reasoning grasping and 75.00% for pre-grasp operation grasping. By delegating spatial regression to dedicated geometric vision engines and grounding VLM reasoning in explicitly generated grasp candidates, the proposed architecture mitigates spatial hallucination while enabling task-aware grasp selection for autonomous physical manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16436v1
- Authors: Shayan Ahmadi, Amir Arsalan Nematollahi, Mehdi Tale Masouleh, Ahmad Kalhor
- Published: 2026-12-10T09:39:17Z
- Age days: 2

</details>
