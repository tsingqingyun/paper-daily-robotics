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
url: "https://arxiv.org/abs/2612.16165v1"
published: "2026-12-10T05:50:50Z"
age_days: 2
score: 30
created: 2026-12-13
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> SafeHive 让机器人在连续做任务时，记住眼下看不见的风险。它把物体和关系挂到空间地标上，执行前按计划查找相关记忆，发现风险就把理由交给规划模型重排动作。

## 问题

机器人要在同一环境里连续完成多项任务，上一个任务改变的物体状态和空间关系可能延续到下一个任务。仅看当前画面或增加安全提示，无法可靠地找回已经离开视野的具体物体和关系。把全部历史都交给模型，又会随任务累积增大检索与推理负担 [S1](https://arxiv.org/html/2612.16165v1#abstract1.1)[S4](https://arxiv.org/html/2612.16165v1#S1.p3.1)[S7](https://arxiv.org/html/2612.16165v1#S2.SS2.p1.1)。

### 用一个例子理解

理解用例（非论文实验）。机器人上一轮见过接线板插线后被收进某张桌子的下层，下一轮接到指令要在桌边给花盆加水。当前画面看不到接线板，系统从桌子附近的记忆调回相关物体和关系，把风险及理由交给规划器，输出先换到另一处再加水的计划。

## 创新点或方法

常见做法是按眼前场景判风险。SafeHive 在运行时把语义地图中的粗粒度地标做成一层图，把视觉识别出的细粒度物体及关系通过点云对齐挂到地标上。新观测用于合并对象，已执行的动作也用于更新受影响的关系。检查计划时先检索相关局部，再迭代扩大邻域。风险及其理由会在执行前反馈给视觉语言规划器。节选描述的持续学习发生在图记忆中，未说明在这条任务流中更新规划器权重 [S1](https://arxiv.org/html/2612.16165v1#abstract1.1)[S11](https://arxiv.org/html/2612.16165v1#S4.F2) [S12](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS2.p2.1) [S13](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS3.p1.1) [S14](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS3.p2.2)。

### 方法如何工作

1. 用深度观测和语义地图定位粗粒度地标，为历史记录提供空间索引。
2. 把识别出的物体关联到地标，用点云合并重复观测，并随动作修改关系，保持跨任务上下文。
3. 对计划动作先查相关局部，逐步扩大搜索邻域，以便补回当前视野没提供的风险信息。
4. 若预测到风险，将触发条件和理由发回规划器，让它在执行前修改动作序列。

### 必要术语

- 空间锚定：把物体和关系关联到地图中的地标；本文用它按位置组织跨任务记忆。
- 子图检索：从大图里取一部分相关节点与关系；本文用逐步扩大的局部搜索支撑风险判断。
- 安全完成率：同一次执行同时达到任务目标和安全条件的比例；本文用它衡量真正安全地完成了多少任务。

## 证据

仿真把 IS-Bench 改成第一视角 RGB-D 的连续任务，三种场景各报告十次运行的结果。相对 Base、CoT、SaP 和去掉图记忆的版本，SafeHive 在三个场景的最终完成率和安全完成率最高，违规率最低。比如洗衣序列中，SafeHive 与 SaP 的完成率约为 69% 对 55%，违规率约为 11% 对 22%，安全完成率却只差约两个百分点 [S17](https://arxiv.org/html/2612.16165v1#S5.SS1.SSS1.p1.1) [S18](https://arxiv.org/html/2612.16165v1#S5.F4) [S19](https://arxiv.org/html/2612.16165v1#S5.SS2.p1.1)[S23](https://arxiv.org/html/2612.16165v1#S5.SS2.p4.1)。十次真机运行的汇总中，其他方法的安全完成率在任务 2 后停滞，SafeHive 到任务 5 仍有新增安全完成 [S22](https://arxiv.org/html/2612.16165v1#S5.F5)[S25](https://arxiv.org/html/2612.16165v1#S5.SS3.p1.1)。这些对照支持记忆在所测任务链中有用，收益大小随任务而变。

## 局限

作者指出记忆依赖预定义的物体类别和空间关系 [S26](https://arxiv.org/html/2612.16165v1#S6.p2.1)。我会核查物体被人移走后旧记录多久能被纠正，以及图增长时检索成本如何变化。真机曲线支持所测任务链上的表现，扩大到更长任务流仍取决于记忆更新与定位的可靠性。

- **判断**：值得读到关系怎样随动作更新，以及洗衣任务的三条指标曲线，因为它们分别决定方法能记住什么、改进算不算安全完成。

## 研究关联

若风险来自先前发生过的事，值得保留能定位、也能随动作更新的物体关系。评估时应单独统计同一次执行里既完成任务又满足安全条件的比例，否则总体完成率和违规率可能掩盖两种结果是否出现在同一批执行中。

### 下一步读哪里

先读 [S12](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS2.p2.1) [S13](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS3.p1.1) [S14](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS3.p2.2)，检查同一物体如何跨视角合并、旧关系如何删改。再查检索何时停止及记忆规模与延迟的关系，并对照 [S20](https://arxiv.org/html/2612.16165v1#S5.SS2.p2.1) [S21](https://arxiv.org/html/2612.16165v1#S5.SS2.p3.1) [S22](https://arxiv.org/html/2612.16165v1#S5.F5) [S23](https://arxiv.org/html/2612.16165v1#S5.SS2.p4.1) [S24](https://arxiv.org/html/2612.16165v1#S5.SS2.p5.1) [S25](https://arxiv.org/html/2612.16165v1#S5.SS3.p1.1) 看去掉图记忆后损失集中在哪些任务。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：30
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.16165v1
- 获取时间：2026-12-13T00:13:28.137164+00:00
- [S1] [Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents · 正文段落 1](https://arxiv.org/html/2612.16165v1#abstract1.1)
- [S2] [I Introduction · 正文段落 2](https://arxiv.org/html/2612.16165v1#S1.p1.1)
- [S3] [I Introduction · 正文段落 3](https://arxiv.org/html/2612.16165v1#S1.p2.1)
- [S4] [I Introduction · 正文段落 4](https://arxiv.org/html/2612.16165v1#S1.p3.1)
- [S5] [I Introduction · 正文段落 6](https://arxiv.org/html/2612.16165v1#S1.p5.1)
- [S6] [II-A Robot Task Planning · 正文段落 7](https://arxiv.org/html/2612.16165v1#S2.SS1.p1.1)
- [S7] [II-B Safety in Robotics · 正文段落 8](https://arxiv.org/html/2612.16165v1#S2.SS2.p1.1)
- [S8] [II-C Lifelong Learning for Embodied Agents · 正文段落 9](https://arxiv.org/html/2612.16165v1#S2.SS3.p1.1)
- [S9] [III Problem Formulation · 正文段落 14](https://arxiv.org/html/2612.16165v1#S3.p2.2)
- [S10] [III Problem Formulation · 正文段落 16](https://arxiv.org/html/2612.16165v1#S3.p2.3)
- [S11] [IV-A1 Hierarchical Graph Memory Formulation · 正文段落 23](https://arxiv.org/html/2612.16165v1#S4.F2)
- [S12] [IV-A2 Coarse-Grained Layer Construction · 正文段落 28](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS2.p2.1)
- [S13] [IV-A3 Fine-Grained Layer Construction · 正文段落 32](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS3.p1.1)
- [S14] [IV-A3 Fine-Grained Layer Construction · 正文段落 35](https://arxiv.org/html/2612.16165v1#S4.SS1.SSS3.p2.2)
- [S15] [IV-C VLM-Driven Task Planning · 正文段落 58](https://arxiv.org/html/2612.16165v1#S4.F3)
- [S16] [V Experiments · 正文段落 59](https://arxiv.org/html/2612.16165v1#S5.p1.1)
- [S17] [V-A1 Task Settings · 正文段落 60](https://arxiv.org/html/2612.16165v1#S5.SS1.SSS1.p1.1)
- [S18] [V-A3 Implementation Details · 正文段落 68](https://arxiv.org/html/2612.16165v1#S5.F4)
- [S19] [V-B Simulation Experiment Results · 正文段落 69](https://arxiv.org/html/2612.16165v1#S5.SS2.p1.1)
- [S20] [V-B Simulation Experiment Results · 正文段落 70](https://arxiv.org/html/2612.16165v1#S5.SS2.p2.1)
- [S21] [V-B Simulation Experiment Results · 正文段落 71](https://arxiv.org/html/2612.16165v1#S5.SS2.p3.1)
- [S22] [V-B Simulation Experiment Results · 正文段落 72](https://arxiv.org/html/2612.16165v1#S5.F5)
- [S23] [V-B Simulation Experiment Results · 正文段落 73](https://arxiv.org/html/2612.16165v1#S5.SS2.p4.1)
- [S24] [V-B Simulation Experiment Results · 正文段落 74](https://arxiv.org/html/2612.16165v1#S5.SS2.p5.1)
- [S25] [V-C Real-World Experiment Results · 正文段落 75](https://arxiv.org/html/2612.16165v1#S5.SS3.p1.1)
- [S26] [VI Conclusion · 正文段落 94](https://arxiv.org/html/2612.16165v1#S6.p2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Embodied agents operating in open-world environments require lifelong learning capabilities to accumulate knowledge and accomplish a stream of diverse tasks continuously. Recent advances in large Vision-Language Models (VLMs) have revolutionized high-level task planning for embodied agents through rich semantic priors and zero-shot reasoning, but ensuring physical safety remains a critical challenge. Existing methods primarily treat safety as an instantaneous judgment based on the current observation, leaving agents with no persistent awareness of potential hazards encountered previously. Especially in lifelong scenarios, an agent continuously faces new safety hazards that are never reset. To bridge this gap, this paper proposes a novel spatially-grounded lifelong memory to achieve safe VLM-driven task planning. Specifically, we introduce a hierarchical graph memory that decouples coarse-grained topological landmarks from fine-grained objects spatially anchored to the coarse-grained objects. To prevent graph-based reasoning from becoming computationally intractable as the memory scales linearly with experience, we design an iterative retrieval-and-reasoning mechanism based on the hierarchical structure to predict risks. This mechanism progressively expands its search neighborhood to extract subgraphs, enabling precise and efficient risk prediction. When a potential hazard is detected, the generated risk signals and justifications are passed back to the VLM planner to trigger replanning before action execution. We evaluate the proposed framework across both simulated environments and real-world robotic platforms involving various hazards. The results demonstrate that our method has achieved higher lifelong success and safe success rates with lower safety violation rates than existing methods, highlighting the benefits of efficiently retaining safety-critical knowledge across tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16165v1
- Authors: Siyuan Li, Zhiyong Lu, Taiyan Lang, Yichao Zhu, Jing He, Aoqi Yan, Peng Liu, Wangmeng Zuo
- Published: 2026-12-10T05:50:50Z
- Age days: 2

</details>
