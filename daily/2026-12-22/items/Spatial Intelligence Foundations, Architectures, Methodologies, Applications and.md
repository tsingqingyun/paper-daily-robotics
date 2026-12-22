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
url: "https://arxiv.org/abs/2612.31362"
published: "Mon, 21 Dec 2026 00:00:00 -0500"
age_days: 0
score: 42
created: 2026-12-22
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges

> [!summary] 这篇论文到底做了什么（基于摘要）
> 《Spatial Intelligence》是一本空间智能研究手册，帮助读者理清机器怎样从图像、语言等输入中建立空间关系，再用这些关系推理、生成场景或指导行动。它最实用的地方是把分散在多个领域的问题放到一条可以逐段检查的处理流程里。

## 问题

一个系统可以认出桌上的杯子，也能听懂“拿后面那个”，却仍可能选错目标。问题可能出在看不清遮挡关系、没有弄清“后面”相对谁而言，或者无法把语言指向的物体与视觉中的对象对应起来。手册关注的难点是，这些能力分别由视觉、语言、三维建模和机器人等领域研究，读者需要一套能把它们联系起来的概念体系。

### 用一个例子理解

理解用例（非论文实验）：输入两个视角的厨房照片和“水壶左边、盘子后面的是什么”。系统先对应两张图里的水壶和盘子，确定方位所依据的视角，随后找出同时满足两种位置关系的物体，输出“蓝色杯子”。

## 创新点或方法

作者先回顾空间表示如何演变，给出空间智能的工作定义，再分别考察图像、三维结构、随时间变化的场景、语言和声音如何表达空间信息，以及不同输入如何相互对应。在此基础上，手册按感知、推理和生成整理方法，讨论目标检测与分割、符号与几何推理、大模型推理、场景和视频生成等方向。随后用具身智能、增强现实、地理空间系统等应用检查这些能力面临的实际要求，最后讨论评测和部署。整本手册没有统一的模型训练或推理流程，摘要也未展开各类方法的训练细节。

### 方法如何工作

1. 确定任务需要描述哪些空间关系，明确位置、方向和时间变化中哪些信息必须保留。
2. 检查不同输入各自能表达什么，再建立对象间的跨模态对应，让后续推理有共同依据。
3. 从感知结果中提取对象与关系，结合任务选择几何、符号或大模型推理方法，得到空间判断。
4. 考察这些判断怎样用于场景生成或实际行动，再回到应用中检查需要哪些评测条件。这是手册的阅读逻辑，具体算法摘要只说明到此。

### 必要术语

- 空间表示：机器用来记录物体位置、形状和相互关系的信息形式；手册用它串联不同输入模态。
- 跨模态对齐：确认语言、图像等输入指向的是否为同一对象或关系；是综合多种空间线索的基础。
- 4D 建模：描述三维场景随时间怎样变化；用于理解运动和动态环境。

## 证据

摘要明确列出全书五部分的组织方式和覆盖主题，能够支持它是一份跨领域研究索引的判断。摘要没有给出统一测试环境、对比算法、指标或实验结果，也没有说明文献筛选标准。仅凭这些材料，无法判断哪种空间表示在具体任务上更有效，或这套分类覆盖了多少已有研究。

## 局限

手册把感知、推理和生成放在同一条叙述线上，但实际系统可能反复观察、行动和修正判断。我会核查它对这种交互过程讨论得多深，尤其是如何评测系统在视角变化后能否维持一致的空间判断。

- **判断**：适合按问题查读，建议先看第二部分的空间表示与第三部分的推理，再带着具体能力缺口去读应用章节。

## 研究关联

遇到空间任务失败时，可以先把同一个问题拆成几道独立的小题。例如先确认系统能否找到物体，再检查它能否判断相对位置，最后检查它能否根据关系选择动作。这样更容易决定下一步该改数据、表示方式，还是推理与控制。

### 下一步读哪里

先看第二部分如何处理跨模态对应和坐标参照，再看第三部分如何区分几何推理与语言推理。最后到第五部分核查作者推荐的基准能否区分物体识别、空间推理和实际行动错误。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：42
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-22/Spatial Intelligence Foundations, Architectures, Methodologies, Applications and.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.31362v1 Announce Type: new Abstract: The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling, spatial intelligence spans a broad range of research domains and applications. This handbook offers a systematic and forward-looking overview of spatial intelligence, bridging insights across computer vision, natural language processing, 3D/4D modeling, robotics, and cognitive reasoning. We organize it into five parts. Part I motivates why spatial intelligence matters now, traces how the representation of space has evolved, and gives a working definition. Part II lays the groundwork in Spatially Aware Representation, where we study representations across single modalities (2D, 3D, 4D, language, audio, etc.) and their cross-modal alignment. Part III follows the full pipeline from Perception to Generation, including perception (e.g., detection, segmentation), reasoning (e.g., symbolic, geometric, LLM-driven), and generation (e.g., scene, video, world synthesis). Part IV turns to Applications, spanning embodied agents, virtual/augmented realities, geo-spatial systems, biomedical domains, intelligent assistants, and further fields such as construction, sports, and cultural heritage. Finally, Part V, Discussions and Futures, examines what spatial intelligence requires and discusses research gaps, benchmarking, and directions for real-world deployment. By synthesizing principles from AI, cognitive science, and spatial computing, this handbook aims to serve as both a reference for researchers and a practical guide for developers. We hope it inspires work toward building agents and systems that are spatially aware, robustly generalizable, and deeply grounded in real-world interactions.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.31362
- Authors: Shengqiong Wu, Yu Zhao, Tianjie Ju, Jundong Xu, Bobo Li, Jingkang Yang, Shulin Tian, Daoan Zhang, Yanguang Zhao, Xuan Ju, Haoyu Zhao, Yuchen Zhou, Xiangtai Li, Zhedong Zheng, Joy Hsu, Xin Kong, Ruining Li, Cheng Zhang, Chengzu Li, Jiafei Duan, Yu Bryan Zhou, Kenneth Li, Chuanxia Zheng, Lei Cui, Furu Wei, Elisa Ricci, Nanyun Peng, Paul Pu Liang, Ziwei Liu, Heng Ji, Steven K. Feiner, Kai-Wei Chang, Jianfei Cai, Jiebo Luo, Yong Jae Lee, Nicu Sebe, Andrew J. Davison, Ming-Hsuan Yang, Hao Fei
- Published: Mon, 21 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
