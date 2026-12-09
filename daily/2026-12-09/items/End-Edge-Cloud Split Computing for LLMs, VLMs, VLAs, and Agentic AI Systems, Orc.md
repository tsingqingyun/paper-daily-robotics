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
url: "https://arxiv.org/abs/2612.10434v1"
published: "2026-12-07T06:38:09Z"
age_days: 1
score: 40
created: 2026-12-09
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> 这篇端边云拆分计算综述研究感知、推理和执行分布在不同设备时，怎么保证整项任务顺利完成。它的分析方法把计算放置、跨层传输、状态管理和运行时调度放进同一条执行链。

## 问题

端设备独自运行会受算力、内存和能耗约束，全部送远端则要等通信、排队和服务响应。传统按网络层切分能回答在哪算哪几层，但生成模型还要反复读取缓存，智能体的工具依赖可能在执行中才出现，机器人收到远端结果时现场也可能已经变了。[S5](https://arxiv.org/html/2612.10434v1#S1.p1.1)[S6](https://arxiv.org/html/2612.10434v1#S1.p2.1)[S28](https://arxiv.org/html/2612.10434v1#S6.p1.1)

### 用一个例子理解

理解用例（非论文实验）：巡检机器人拍到通道旁堆了箱子，只把相关图像和采集时间发给边缘服务器，请它建议绕行方向。本地控制器继续处理实时避障。建议回来后先核对画面是否仍有效，过期则丢弃并继续本地减速或停车。

## 创新点或方法

作者用结构化叙述综述比较推理期协作方案。先看拆分单位是网络层、计算阶段、完整请求还是子任务，再追踪边界上传的是中间特征、缓存还是动作，以及状态放在哪里。最后看系统能否根据网络和负载改模型、压缩率或动作时域，并计入切换开销。分析范围主要是推理与运行时，分布式训练只在能解释跨层机制时作为背景。[S9](https://arxiv.org/html/2612.10434v1#S2.SS3.p1.1)[S10](https://arxiv.org/html/2612.10434v1#S2.SS3.p2.1)[S13](https://arxiv.org/html/2612.10434v1#S3.SS3.p2.1) [S14](https://arxiv.org/html/2612.10434v1#S3.SS4.p3.1) [S15](https://arxiv.org/html/2612.10434v1#S3.SS4.p3.2) [S16](https://arxiv.org/html/2612.10434v1#S3.T3.2)

### 方法如何工作

1. 标出工作流中前后依赖的计算和状态，找出哪些步骤必须等待结果，哪些能并行继续。
2. 把计算放到端、边或云，同时确定需要传输的数据及状态归属，因为消息大小和新鲜度都影响可用性。
3. 定义网络、负载或物理状态变化时能调整的决策，计入切换成本并约定远端失联时的本地行为。
4. 在同一任务条件下对照可行的本地、远端和静态基线，既测计算通信，也检查结果是否按时支持任务完成。

### 必要术语

- 功能拆分：把感知、规划或执行等工作分给不同计算层；在本文中用来分析比网络层切分更大的执行单位。
- 分布式状态：工作流在不同设备保存并依赖的上下文，如语言模型缓存或机器人位姿；在本文中决定跨层接续和迁移的成本。
- 动作年龄：动作所依据的观测到实际执行之间经过的时间；在本文中用于判断远端结果是否仍适合当前状态。

## 证据

证据来自所综述工作的分析模型、仿真、回放、硬件测量和真实部署，节选未给出统一环境下的汇总成绩。[S10](https://arxiv.org/html/2612.10434v1#S2.SS3.p2.1)[S31](https://arxiv.org/html/2612.10434v1#S8.SS4.p1.1) [S32](https://arxiv.org/html/2612.10434v1#S8.SS4.p2.1) [S33](https://arxiv.org/html/2612.10434v1#S8.SS4.p3.1) 例如 [S33](https://arxiv.org/html/2612.10434v1#S8.SS4.p3.1) 引用 EmbodiedIntentBench 的仿真无人机任务回放，离线目标召回率 87.5% 的配置完成 16 种任务条件中的 1 种，召回率 78.5% 的配置完成 14 种。这个对比支持在该回放中同时看识别和任务完成，节选未交代两套配置的具体差异，无法据此确定造成差距的单一因素。

## 局限

作者将文献整理界定为定向的结构化叙述，并提醒经验结果只覆盖所测条件，形式安全保证还需明确环境假设及感知和执行边界。[S10](https://arxiv.org/html/2612.10434v1#S2.SS3.p2.1)[S29](https://arxiv.org/html/2612.10434v1#S6.SS5.p3.1) 我会核查关键结论在不同网络和并发条件下能否复现，以及哪些结果来自物理部署、哪些只在仿真或回放中成立。[S32](https://arxiv.org/html/2612.10434v1#S8.SS4.p2.1)[S35](https://arxiv.org/html/2612.10434v1#S8.SS4.p4.1)

- **判断**：值得读到任务依赖和评测章节，用来审查一个端边云系统是否把通信、等待和恢复的代价都算进结果。

## 研究关联

设计拆分点时，可以给每条跨设备消息标记它基于何时的状态、最迟什么时候能用，以及过期后本地还能怎么执行。这样能发现一种常见漏项，某个模型阶段变快了，但整个工作流仍可能因为等待远端结果而耽误任务。

### 下一步读哪里

先看 [S16](https://arxiv.org/html/2612.10434v1#S3.T3.2) 对照不同工作负载依赖的状态，再用 [S34](https://arxiv.org/html/2612.10434v1#S8.T8.2)[S35](https://arxiv.org/html/2612.10434v1#S8.SS4.p4.1) 检查比较对象、通信、尾部时延和能耗统计边界。读机器人部分时，用 [S28](https://arxiv.org/html/2612.10434v1#S6.p1.1)[S29](https://arxiv.org/html/2612.10434v1#S6.SS5.p3.1) 追问远端动作由谁验证，以及晚到或断连时如何继续运行。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.10434v1
- 获取时间：2026-12-09T00:12:48.351188+00:00
- [S1] [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions · 正文段落 1](https://arxiv.org/html/2612.10434v1#p1.1)
- [S2] [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions · 正文段落 2](https://arxiv.org/html/2612.10434v1#p1.2)
- [S3] [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions · 正文段落 3](https://arxiv.org/html/2612.10434v1#p1.3)
- [S4] [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions · 正文段落 4](https://arxiv.org/html/2612.10434v1#p1.4)
- [S5] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.10434v1#S1.p1.1)
- [S6] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.10434v1#S1.p2.1)
- [S7] [1 Introduction · 正文段落 17](https://arxiv.org/html/2612.10434v1#S1.p6.1)
- [S8] [2 Background, Scope, and Related Surveys · 正文段落 18](https://arxiv.org/html/2612.10434v1#S2.p1.1)
- [S9] [2.3 Scope and Literature Review Method · 正文段落 23](https://arxiv.org/html/2612.10434v1#S2.SS3.p1.1)
- [S10] [2.3 Scope and Literature Review Method · 正文段落 24](https://arxiv.org/html/2612.10434v1#S2.SS3.p2.1)
- [S11] [2.4 Positioning Relative to Existing Surveys · 正文段落 25](https://arxiv.org/html/2612.10434v1#S2.SS4.p1.1)
- [S12] [2.4 Positioning Relative to Existing Surveys · 正文段落 27](https://arxiv.org/html/2612.10434v1#S2.T1.2)
- [S13] [3.3 Execution Coordination and Runtime Adaptation · 正文段落 37](https://arxiv.org/html/2612.10434v1#S3.SS3.p2.1)
- [S14] [3.4 A Common Systems Formulation · 正文段落 42](https://arxiv.org/html/2612.10434v1#S3.SS4.p3.1)
- [S15] [3.4 A Common Systems Formulation · 正文段落 44](https://arxiv.org/html/2612.10434v1#S3.SS4.p3.2)
- [S16] [3.4 A Common Systems Formulation · 正文段落 46](https://arxiv.org/html/2612.10434v1#S3.T3.2)
- [S17] [4.1 Structural Partitioning and Dynamic Model Placement · 正文段落 50](https://arxiv.org/html/2612.10434v1#S4.SS1.p2.1)
- [S18] [4.1 Structural Partitioning and Dynamic Model Placement · 正文段落 52](https://arxiv.org/html/2612.10434v1#S4.SS1.p4.1)
- [S19] [4.2 Phase Disaggregation and Distributed Inference State · 正文段落 56](https://arxiv.org/html/2612.10434v1#S4.SS2.p2.1)
- [S20] [4.2 Phase Disaggregation and Distributed Inference State · 正文段落 58](https://arxiv.org/html/2612.10434v1#S4.SS2.p4.1)
- [S21] [4.3 Model Routing, Escalation, and Migration · 正文段落 59](https://arxiv.org/html/2612.10434v1#S4.SS3.p1.1)
- [S22] [4.4 Distributed Speculative Decoding · 正文段落 65](https://arxiv.org/html/2612.10434v1#S4.SS4.p4.1)
- [S23] [4.5 Multi-Request Serving and Runtime Orchestration · 正文段落 66](https://arxiv.org/html/2612.10434v1#S4.SS5.p1.1)
- [S24] [Synthesis. · 正文段落 70](https://arxiv.org/html/2612.10434v1#S4.SS5.SSS0.Px1.p1.1)
- [S25] [5.2 Task-Oriented Representation Selection and Coding · 正文段落 77](https://arxiv.org/html/2612.10434v1#S5.SS2.p2.1)
- [S26] [5.2 Task-Oriented Representation Selection and Coding · 正文段落 78](https://arxiv.org/html/2612.10434v1#S5.SS2.p3.1)
- [S27] [5.2 Task-Oriented Representation Selection and Coding · 正文段落 79](https://arxiv.org/html/2612.10434v1#S5.SS2.p4.1)
- [S28] [6 End–Edge–Cloud Split Computing for VLAs · 正文段落 91](https://arxiv.org/html/2612.10434v1#S6.p1.1)
- [S29] [6.5 Semantic Planning, Fallback, and Execution Assurance · 正文段落 105](https://arxiv.org/html/2612.10434v1#S6.SS5.p3.1)
- [S30] [7.4 Multi-Agent Scheduling and Resource Management · 正文段落 123](https://arxiv.org/html/2612.10434v1#S7.SS4.p1.1)
- [S31] [8.4 Evaluation Across Model, System, Workflow, and Application Levels · 正文段落 140](https://arxiv.org/html/2612.10434v1#S8.SS4.p1.1)
- [S32] [8.4 Evaluation Across Model, System, Workflow, and Application Levels · 正文段落 141](https://arxiv.org/html/2612.10434v1#S8.SS4.p2.1)
- [S33] [8.4 Evaluation Across Model, System, Workflow, and Application Levels · 正文段落 142](https://arxiv.org/html/2612.10434v1#S8.SS4.p3.1)
- [S34] [8.4 Evaluation Across Model, System, Workflow, and Application Levels · 正文段落 144](https://arxiv.org/html/2612.10434v1#S8.T8.2)
- [S35] [8.4 Evaluation Across Model, System, Workflow, and Application Levels · 正文段落 145](https://arxiv.org/html/2612.10434v1#S8.SS4.p4.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI Systems, Orc.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. We analyze their trade-offs across computational placement, information representation, state management, communication, and execution coordination, highlighting how these trade-offs evolve from language generation and multimodal understanding to agentic reasoning and closed-loop embodied execution. Building on this analysis, we identify fundamental systems challenges and emerging research opportunities in adaptive decomposition and reasoning, semantic communication and distributed state, temporally consistent embodied execution, cross-layer co-design and resilient orchestration, and application-centric evaluation. This survey provides a systems perspective on the transition from distributed model inference toward adaptive hierarchical intelligence.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.10434v1
- Authors: Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu, Pratyoy Das, Hangyeol Jung, Kapil Agrawal, Hamidreza Alikhani, Wenjun Huang, Tamoghno Das, Yuqiao Li, Walaa Amer, Yerin Cho, Sitao Huang, Nalini Venkatasubramanian, Marco Levorato, Nikil Dutt
- Published: 2026-12-07T06:38:09Z
- Age days: 1

</details>
