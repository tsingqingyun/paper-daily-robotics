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
url: "https://arxiv.org/abs/2612.15307"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-11
concepts: ["多模态基础模型", "智能体 Agent", "世界模型"]
---

# WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction

> [!summary] 这篇论文到底做了什么（基于摘要）
> WorldScape 3.0 用一份可执行、可追踪版本的三维场景状态，把从照片建世界、边运行边编辑和多视角渲染接到一起。物理系统更新共享场景，神经渲染器根据场景几何生成连续画面。

## 问题

用户给一张照片或一条指令后，还可能走到新视角、临时添加物体，或让多个角色碰同一个东西。难点是这些活动得持续共享物体的位置、形状和物理状态。一次编辑之后，各人看到的画面、物体随物理作用发生的变化，以及后续编辑依据的场景都得接得上。摘要把这些要求列为系统要解决的问题，未给出具体旧系统的对照表现。

### 用一个例子理解

理解用例（非论文实验）：用户上传书桌照片，然后要求在桌上加一个可打开的盒子。系统先建立可运行的桌面场景，再把带可动盒盖的物体写入场景。用户从一侧掀开盒盖时，物理系统更新盒盖状态，两个观察者的画面都从这次更新生成。

## 创新点或方法

WorldScape 3.0 让多模态模型调用几何感知和确定性验证工具，构建并扩展可执行的显式场景。运行时，语言编辑经过约束检查，作为带版本的状态更新进入持续执行的物理系统。多个视角从同一份权威仿真状态并行渲染，系统还采用分层结构化记忆。训练侧用引擎采集、视频重建、过滤和重写描述来准备数据，并把几何条件渲染模型蒸馏成少步流式渲染器。运行侧则根据几何连续出图，并管理跨帧缓存。摘要未交代编辑冲突的解决规则。

### 方法如何工作

1. 把照片、视频或指令交给带几何和验证工具的多模态模型，得到可供物理系统执行和后续修改的三维场景。
2. 用户探索或发出编辑指令时，系统检查并写入带版本的场景变动，让模拟能在继续运行时接收新状态。
3. 由集中式物理模拟更新共享状态，各视角并行读取它，让同一个动作的结果进入不同观察者的画面。
4. 渲染器结合当前几何和先前的流式信息生成下一批画面。训练阶段通过蒸馏减少生成所需步数，运行阶段用缓存延续上下文。

### 必要术语

- 白盒场景表示：可以检查和修改的显式场景记录；这里用它连接编辑、物理模拟与渲染。
- 权威仿真：由一个共享模拟确定物体的当前状态；各视角据此生成各自画面。
- 因果流式渲染：利用当前条件和已有上下文连续生成画面；这里用来跟上仍在演化的场景。
- KV 缓存：保存模型处理过的上下文信息以便后续复用；这里用于连续画面生成时管理历史信息。

## 证据

摘要报告在端到端流式运行环境中验证了未预设时长上限的运行和单照片重建，流式渲染速度超过 30 FPS。摘要未给硬件、分辨率、同时渲染的视角数、重建误差、交互延迟或基线。由此可以判断作者做了哪些系统验证，持续运行多久后会积累可见误差、多人负载下还能维持多少帧率仍待核查。

## 局限

从单张照片补出的遮挡区域可能有多种合理结构，系统的物理一致性与真实场景还原精度是两项需要分别核查的性质。摘要还没有交代跨视角一致性的测法，因此暂时难以判断长时间交互后几何状态与画面是否会逐渐偏离。

- **判断**：值得读系统实现，优先看共享状态如何接住实时编辑并传给物理和渲染，因为这一接口直接决定编辑后各视角能否继续对得上。

## 研究关联

交互世界可以先确定哪份状态拥有物体属性和物理结果的最终解释权，再让语言编辑、场景模拟和画面生成围绕它工作。需要多个视角共享物体，或需要查清一次编辑改了什么时，这种设计尤其值得参考。

### 下一步读哪里

先查场景状态保存哪些属性、一次语言编辑何时变成所有视角都能看到的状态，以及回滚或冲突如何处理。再核对 30 FPS 的负载条件、最长运行的实测时长，以及多视角一致性和单图重建各自用了什么指标。

- **概念**：多模态基础模型 智能体 Agent 世界模型
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/WorldScape 3.0 Reality-Grounded Agentic World Models for Open-Ended Interaction.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.15307v1 Announce Type: new Abstract: Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one evolving state. We introduce WorldScape 3.0, a reality-grounded agentic world modeling framework built upon an executable, versioned, and extensible white-box scene representation, offering four core capabilities: (1) Open-ended agentic world construction: from a single photo, monocular video, natural language, or multimodal input, our Agentic World Model equips foundation multimodal language models with geometric perception and deterministic verification tools to construct, refine, and expand physically grounded 3D worlds as users explore. (2) Live in-process interactive editing: it supports live editing during real-time physics and causal neural streaming, unifying versioned state updates, guarded language control, on-the-fly articulation, embodied manipulation, and visual re-anchoring without interrupting simulation. (3) Data-aligned real-time neural rendering: backed by a multi-source data engine uniting 3D engine capture, video-to-3D white-box reconstruction, multimodal filtering, and evidence-grounded recaptioning, our geometry-conditioned Render World Model is distilled into a few-step causal streaming renderer with adaptive KV-cache management exceeding 30 FPS. (4) Scalable multi-agent interaction and memory: centralized authoritative simulation with parallel per-view rendering and hierarchical structured memory preserves cross-view coherence. Validated in an end-to-end streaming runtime across unbounded-horizon rollouts and single-photo reconstructions, WorldScape 3.0 lays a practical foundation for interactive entertainment, content creation, and embodied AI.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.15307
- Authors: Jianjie Fang, Xin Zhang, Peizhi Tang, Zhiheng Zheng, Zhaolu Wang, Ziyou Wang, Liangwei Qin, Lizhi Sun, Rongze Tang, Yuhao Shi, Jiacheng Xu, Xuyuan Liu, Honglin Zhang, Hongjin Chen, Haisheng Su, Chen Gao, Xinlei Chen, Wei Wu, Yong Li
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
