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
url: "https://arxiv.org/abs/2612.39800"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 34
created: 2026-12-26
concepts: ["世界模型", "机器人学习", "Sim2Real", "具身智能评测与基准"]
---

# From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

> [!summary] 这篇论文到底做了什么（基于摘要）
> 生成一个看起来像抽屉柜的三维模型容易，让抽屉能在仿真里正确拉开更难。From Parts to Sim 把细小的几何零件和真正一起运动的刚体分开表示，再从零件出发生成运动结构和物理属性。

## 问题

机器人需要在仿真里抓、推、拉物体，因此模型必须交代哪些零件固定在一起、哪些部件能相对运动，以及关节如何响应外力。先生成外形再补运动关系，容易让后加的结构与几何不匹配。另一种做法让几何零件和运动刚体一一对应，也有矛盾：保留每个装饰细节会让物理结构过于复杂，合并零件又可能损失外形细节。

### 用一个例子理解

理解用例（非论文实验）：假设要生成一个带拉手的抽屉柜。模型分别描述拉手、面板、抽屉盒和柜体的几何，再把前三者归到一起运动的刚体，给它与柜体之间设置可滑动的关节。最终资产应让机器人拉住把手时带动整个抽屉。

## 创新点或方法

作者把物体分成两个相互关联的层次。几何层保留细小零件，运动层描述哪些部分构成同一个刚体。模型采用自底向上的自回归生成方式，利用已经生成的内容继续生成相关结构，把几何、关节关系和包括关节动力学在内的物理属性放进同一个生成过程。训练时，作者建设数据处理流程，把大量带零件信息的几何数据与能直接仿真的资产共同用于训练，缓解完整物理标注稀缺的问题。推理时生成相互关联的资产信息，具体输入条件和生成顺序摘要未说明。

### 方法如何工作

1. 整理带零件信息的几何数据和带关节、物理属性的仿真资产，让两类数据共同支持训练。
2. 用细粒度零件表达局部外形，保留物体可见的结构细节。
3. 建立零件与运动刚体之间的对应关系，让固定在一起的多个零件共享运动。
4. 利用已有生成内容继续生成关节关系和物理属性，得到可用于仿真的资产。摘要只说明到此，具体编码和解码顺序尚不清楚。

### 必要术语

- 刚体连杆：运动时内部各部分相对位置不变的整体；本文允许多个几何零件对应一个连杆。
- 自回归生成：根据已经生成的内容继续生成后续内容；本文用它组织从零件到物体运动结构的生成。
- 关节动力学：描述关节受到作用力后怎样运动的物理规律；本文将相关属性纳入资产生成。

## 证据

摘要称，几何保真度、关节运动准确性和仿真可执行性三方面均达到当时最佳水平。作者还用生成资产采集仿真轨迹，训练出的操作策略成功迁移到真实物体。摘要没有列出基准名称、比较方法、指标定义、数值或真机任务范围，因此能确认作者报告了从资产生成到真机迁移的实验，尚无法判断领先幅度和迁移稳定性。

## 局限

仿真器能运行一个物体，与它受力后的表现接近实物之间仍有距离。真机迁移结果值得关注，但要判断物理参数是否准确，还得核查是否测过真实关节阻力、运动范围以及对应的仿真误差。

- **判断**：值得精读两层表示之间的对应关系和训练数据构造，物理真实性则要结合具体评测再判断。

## 研究关联

建模时可以先问，哪些细节影响机器人看见什么，哪些细节影响物体怎么动。两者需要的粒度不同。把它们分开表示，还能让只有几何标注的数据参与学习，减少对完整物理资产的依赖。

### 下一步读哪里

先查几何零件如何归入刚体，以及生成过程中如何避免不合理的关节连接。再看只有几何标注的数据参与哪些训练目标，最后核查仿真可执行性的判定条件和真机迁移的对照组。

- **概念**：世界模型 机器人学习 Sim2Real 具身智能评测与基准
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/From Parts to Sim Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.39800v1 Announce Type: new Abstract: Recent advances in 3D generation have enabled high-quality object synthesis, yet most generated assets remain static, limiting their use in physical simulation and embodied learning. A simulation-ready articulated asset must specify not only its geometry and appearance, but also how its components are organized, how they move, and which physical properties govern their interactions. Existing approaches often recover articulation after geometry generation or represent geometric parts and kinematic links at the same granularity, making it difficult to preserve fine details while maintaining a compact physical structure. We present a bottom-up autoregressive framework that models fine-grained geometric components and rigid kinematic links as distinct but connected levels, enabling the unified generation of geometry, articulation, and simulation-relevant physical attributes, including joint dynamics. To address the scarcity of fully annotated articulated data, we develop a scalable data pipeline and co-train the model using large-scale part-aware geometry and simulation-ready assets. Experiments demonstrate state-of-the-art performance in geometric fidelity, articulation accuracy, and simulation executability. Furthermore, manipulation policies trained on trajectories collected from our generated assets transfer successfully to real-world objects, demonstrating their value for sim-to-real robot learning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.39800
- Authors: Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao, Weipeng Zhong, Qiao Yu, Yunsong Zhou, Jiafei Cao, Chunhua Shen, Guang Chen, Bo Dai, Zhaoyang Lyu
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
