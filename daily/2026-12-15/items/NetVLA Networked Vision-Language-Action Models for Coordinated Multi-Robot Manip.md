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
url: "https://arxiv.org/abs/2612.17748v1"
published: "2026-12-10T22:46:38Z"
age_days: 4
score: 30
created: 2026-12-15
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA"]
---

# NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> NetVLA 让多台机器人共享对现场和任务的理解，同时各自在本地生成动作。服务器负责协调大家怎么配合，机器人自己决定接下来具体怎么动。

## 问题

假设两台机器人要合作搬东西，各自只能看到现场的一部分，还要随时适应物体和同伴的位置变化。独立运行的视觉语言动作模型可能对任务进度理解不一致，一台准备抬起，另一台还在调整抓取位置。把所有机器人的动作都交给服务器生成，又会让本地动作更新受到通信延迟波动的影响。

### 用一个例子理解

理解用例（非论文实验）：两台机械臂合作抬起长托盘。服务器合并两侧相机的观测，判断托盘两端的位置和当前抓取进度，再给两台机械臂分别提供操作上下文。各自生成靠近、抓紧或上抬的动作片段，目标是在双方准备好后再一起移动。

## 创新点或方法

NetVLA 把需要统一判断的部分放在边缘服务器上。服务器把不同机器人、不同时间看到的空间信息合并成持续更新的三维场景，保留有用的历史观测，同时限制过时信息。共享模型据此生成全队共用的协调信息，以及针对每台机器人的上下文。各机器人再用本地模型生成一小段动作。训练时，作者分三个阶段让共享推理和本地动作生成相互适配，还用协作所处的阶段提供监督。推理时按上述分工执行，具体通信频率和延迟处理方式未说明。

### 方法如何工作

1. 汇集各机器人当前及过去的局部观测，补足单个视角看不到的空间区域。
2. 更新共同的三维场景，限制过时信息，减少已移动物体留下的错误位置线索。
3. 从同一场景推断团队协调信息和各自需要的上下文，让不同机器人依据一致的现场判断分工。
4. 本地动作模型根据收到的信息生成各自的连续动作片段，减少逐次向服务器请求动作的需要。

### 必要术语

- 持续更新的三维场景：跨时间保存并更新的空间记录；让机器人利用同伴和历史观测补足当前视野。
- 动作片段：一次生成的连续若干步动作；供机器人在本地执行一小段操作。
- 协作阶段监督：训练时提供任务进行到哪个阶段的信息；帮助模型学习不同机器人何时应该配合。

## 证据

摘要报告，在 RoboFactory 的两至四机器人任务中，NetVLA 平均成功率为 80.9%，比 pi0.5 高 17.7 个百分点。这支持整套方法在该测试环境中的协作效果。摘要没有说明各机器人数量下的独立成绩、通信延迟设置，也没有明确交代是否包含真机验证。

## 局限

本地生成动作仍可能依赖服务器下发的旧上下文。我最想核查的是，通信变慢或同伴突然改变动作时，机器人能否及时修正计划。总体成功率无法单独证明它解决了延迟问题。

- **判断**：值得细读系统架构和通信实验，尤其要弄清共享决策与本地执行之间究竟允许多大的时间差。

## 研究关联

设计协作系统时，可以先区分两种信息的更新需求。大家是否已经抓稳物体，需要共同判断。机械臂下一小段怎么移动，则可以尝试本地计算。这个分工值得在网络延迟不稳定的场景里检验。

### 下一步读哪里

先看三维场景怎样判断旧观测是否仍然有效，再看协作阶段标签来自哪里。最后检查有无改变通信延迟、减少共享信息或移除阶段监督的对照实验，以区分各项设计的贡献。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA
- **筛选分数**：30
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/NetVLA Networked Vision-Language-Action Models for Coordinated Multi-Robot Manip.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Coordinated manipulation among independently controlled robots requires shared task understanding and compatible action execution, under partial observations and evolving workspace dynamics. However, independently executed VLA policies lack a shared reasoning basis for consistent team coordination, whereas centralized joint-action policies make local action updates dependent on varying robot-server communication delays. In this paper, we propose NetVLA, a new networked VLA model for temporally and spatially coordinated multi-robot manipulation. The fundamental idea is to centralize team reasoning over a common scene representation on an edge server, while retaining robot-specific action generation in individual robots. We design a persistent 3D scene that fuses partial observations across robots and time, while preserving useful spatial evidence and limiting stale information. We adopt a shared reasoning backbone to produce common coordination information and robot-specific contexts, and develop local 3D action experts to generate individual action chunks. Moreover, we design a three-stage training procedure with complementary losses to align shared reasoning with local action generation and promote task coordination through collaboration-phase supervision. We evaluate NetVLA in RoboFactory involving two to four robots, where results show that NetVLA achieves 80.9% mean success, exceeding pi0.5 by 17.7 percentage points.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17748v1
- Authors: Jiahe Cao, Qiang Liu
- Published: 2026-12-10T22:46:38Z
- Age days: 4

</details>
