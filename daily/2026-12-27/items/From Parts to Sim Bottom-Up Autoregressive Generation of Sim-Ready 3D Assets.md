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
url: "https://arxiv.org/abs/2612.39800v1"
published: "2026-12-23T19:00:03Z"
age_days: 3
score: 34
created: 2026-12-27
concepts: ["世界模型", "机器人学习", "Sim2Real", "具身智能评测与基准"]
---

# From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

> [!summary] 这篇论文到底做了什么（基于摘要）
> From Parts to Sim 让生成的三维物体既有细致的外形，也有能在仿真里真正活动的部件。关键是把外观上的零件和运动时绑在一起的刚体分开建模，再从细小零件逐步组织出整件物体。

## 问题

生成一只看起来像抽屉柜的模型，离机器人能拉开它还有一段距离。仿真器需要知道哪些部件一起移动、沿哪个方向移动，以及关节运动受哪些物理属性约束。先生成外形再补运动关系，容易遇到几何划分与实际运动不匹配的问题。若强制每个几何零件都对应一个运动单元，细节越丰富，物理结构就越复杂。

### 用一个例子理解

理解用例（非论文实验）：以生成一只抽屉柜为目标，模型分别描述把手、面板和抽屉盒的几何形状，把它们组织成一个共同移动的刚体，再用滑动关节连接柜体，输出机器人可以尝试拉开的仿真资产。

## 创新点或方法

作者把生成过程拆成彼此关联的两个层次。底层保留细粒度几何部件，上层表达哪些部件组成共同运动的刚体，再组织刚体之间的关节关系，并生成关节动力学等物理属性。模型采用自底向上的自回归生成，让后续结构依赖已经生成的内容。训练时共同利用大量带零件信息的几何数据和可仿真资产，缓解完整物理标注稀缺的问题。推理时生成可供仿真使用的资产，摘要未交代输入条件和精确生成顺序。

### 方法如何工作

1. 整理带部件信息的几何数据和可仿真资产，让模型既能接触丰富形状，也能学习运动结构。
2. 从细粒度部件生成几何细节，为判断哪些部分共同运动提供基础。
3. 把部件组织成刚体并描述其连接关系，使视觉上分开的多个零件可以随同一个关节运动。
4. 生成关节动力学等属性，使资产能够进入物理仿真。摘要未说明是否还需额外的修复或筛选。

### 必要术语

- 刚体连杆：内部各部分相对位置固定的运动单元；本文允许它包含多个几何零件。
- 自回归生成：根据已经生成的内容继续生成后续内容；本文用它逐步组织部件和运动结构。
- 关节动力学：描述关节受力后如何运动的物理属性；它影响机器人施力时物体如何响应。

## 证据

摘要称，几何保真度、关节运动准确性和仿真可执行性三方面均达到当时最佳水平。作者还从生成资产上采集轨迹、训练操作策略，并成功迁移到真实物体。摘要没有提供数据集名称、对比方法、各项分数、真机任务或成功率，因此能确认作者验证了从资产生成到真机迁移的路径，无法量化相对已有方案的优势。

## 局限

能在仿真中运行，与运动阻力等属性接近实物，属于不同程度的验证。我会核查关节动力学是否有独立的真实测量对照，以及真机迁移是否比较过其他资产来源，否则难以判断哪些生成属性促成了迁移。

- **判断**：值得细读两层表示如何对应以及两类数据如何共同训练，真机收益的大小则要等看到对照实验再判断。

## 研究关联

当任务同时要求外观细节和物理交互时，可以分别决定视觉上要拆多细、物理上要拆多细。这样把手、饰板等细节可以保留，仿真器只需处理真正存在相对运动的单元。

### 下一步读哪里

先检查几何部件如何归入刚体，以及模型如何表达关节轴和动力学属性。再查只有几何标注的数据参与哪些训练目标，最后看仿真可执行性的判定条件和真机迁移对照。

- **概念**：世界模型 机器人学习 Sim2Real 具身智能评测与基准
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/From Parts to Sim Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Recent advances in 3D generation have enabled high-quality object synthesis, yet most generated assets remain static, limiting their use in physical simulation and embodied learning. A simulation-ready articulated asset must specify not only its geometry and appearance, but also how its components are organized, how they move, and which physical properties govern their interactions. Existing approaches often recover articulation after geometry generation or represent geometric parts and kinematic links at the same granularity, making it difficult to preserve fine details while maintaining a compact physical structure. We present a bottom-up autoregressive framework that models fine-grained geometric components and rigid kinematic links as distinct but connected levels, enabling the unified generation of geometry, articulation, and simulation-relevant physical attributes, including joint dynamics. To address the scarcity of fully annotated articulated data, we develop a scalable data pipeline and co-train the model using large-scale part-aware geometry and simulation-ready assets. Experiments demonstrate state-of-the-art performance in geometric fidelity, articulation accuracy, and simulation executability. Furthermore, manipulation policies trained on trajectories collected from our generated assets transfer successfully to real-world objects, demonstrating their value for sim-to-real robot learning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.39800v1
- Authors: Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao, Weipeng Zhong, Qiao Yu, Yunsong Zhou, Jiafei Cao, Chunhua Shen, Guang Chen, Bo Dai, Zhaoyang Lyu
- Published: 2026-12-23T19:00:03Z
- Age days: 3

</details>
