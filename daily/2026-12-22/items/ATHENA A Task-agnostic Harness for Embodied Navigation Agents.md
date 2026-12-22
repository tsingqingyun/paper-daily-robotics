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
url: "https://arxiv.org/abs/2612.27944"
published: "Mon, 21 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-22
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# ATHENA: A Task-agnostic Harness for Embodied Navigation Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> ATHENA 让视觉语言模型自己判断什么时候需要仔细观察、什么时候调用移动工具、什么时候直接迈出下一步。不同导航任务共用这套简单接口，无需额外训练。

## 问题

按语言指令走到目的地、寻找指定物品、找到照片里的地点，都需要机器人边观察边移动，但每一步需要的信息不同。已有智能体常把行动顺序写成固定工作流，或者为每种任务单独增加模块。换了任务，原有流程可能限制模型根据现场情况决定下一步，也增加了迁移时要重新设计的部分。

### 用一个例子理解

理解用例（非论文实验）：机器人收到“去厨房找到红色水壶”的指令。它先调用移动工具进入厨房，发现台面上有几个相似物体，于是调用感知工具进一步辨认，再直接转向目标并靠近，最后在判断找到水壶时停止。

## 创新点或方法

ATHENA 只提供感知和移动两类工具，把调用时机交给视觉语言模型。模型可以先获取更多感知信息，可以调用移动工具，也可以直接执行基础动作。这样，面对目标不明确的情况，模型有机会先补充信息；目标已经清楚时，则可以直接行动。整个过程发生在推理阶段，作者明确说明无需额外训练。摘要没有给出工具的具体输入输出或内部实现。

### 方法如何工作

1. 把任务要求和当前可用的环境信息交给视觉语言模型，让它判断距离目标还缺什么信息或动作。
2. 当现有信息不足以判断目标时，模型可以调用感知工具，获得下一次决策所需的观察结果。
3. 当行动方向已经明确时，模型可以调用移动工具或直接执行基础动作，改变机器人位置和视角。
4. 根据新的环境信息重新决策，直到模型判断任务完成；感知和移动的次序由模型按现场情况选择。

### 必要术语

- 智能体运行框架（Harness）：把模型、工具和环境连接起来的执行程序；ATHENA 用它让不同导航任务共用一套接口。
- 基础动作（Primitive Action）：机器人能够直接执行的单个动作，例如转向；本文允许模型自行选择这种行动方式。
- 成功率（SR）：达到评测所规定成功条件的任务比例；本文的配置分析说明，理解该指标还需要知道成功条件和执行设置。

## 证据

作者使用能力不同的视觉语言模型，在覆盖 4 类任务的 6 个基准上测试，报告 ATHENA 超过以实际移动执行导航的既有智能体方案。搭配 GPT-6-Astra 时，R2R-CE 成功率为 86.0%（摘要）。作者还将系统部署到 Unitree G1 上进行真实多房间探索，摘要未给真机成功率。另一个重要发现是，单独改变评测配置就能让成功率相差 12 个百分点（摘要）。

## 局限

作者指出评测配置会显著影响结果，因此跨论文比较时尤其需要核对设置。物体搜索中的感知瓶颈也不能直接推广到所有导航任务。真机部署说明系统能够运行，实际可靠性仍需看独立统计。

- **判断**：建议精读评测设置和失败分析，再看工具接口，尤其适合判断导航系统到底需要增加哪些模块。

## 研究关联

如果物体搜索经常失败，可以先检查机器人是否曾经看到目标、看到后是否认出来，再决定是否要改路径规划。作者的分析把物体搜索的主要瓶颈指向感知，而且停止验证和回溯模块没有带来稳定收益，这给排查系统问题提供了具体顺序。

### 下一步读哪里

优先核查哪些评测设置导致了 12 个百分点的差异，以及各基线是否采用相同设置。随后看物体搜索失败如何区分感知与移动原因，再检查不同模型使用同一组工具时的表现和调用成本。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-22/ATHENA A Task-agnostic Harness for Embodied Navigation Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.27944v2 Announce Type: replace Abstract: Frontier VLMs are increasingly capable of decision making for robotics, offering a promising foundation for agentic navigation across tasks such as instruction following, object search, and locating a place shown in a photo. However, prior agentic harnesses often rely on fixed workflows or task-specific modules. We present ATHENA, a minimal task-agnostic harness that equips VLMs with only two types of tools, perception and movement, without task-specific design. The agent decides when to perceive, when to move with tools, and when to act directly with primitive actions. Without extra training, ATHENA outperforms prior agentic harnesses with real movement on six benchmarks across four task families with VLMs of varying capability, reaching 86.0% SR on R2R-CE with GPT-6-Astra. We further deploy ATHENA on a Unitree G1 for real-world multi-room exploration. Our analysis reveals that evaluation configurations alone can shift success rates by 12 points, that perception rather than movement is the main bottleneck for object search, and that additional components such as stop verification or backtracking do not yield consistent gains, supporting a minimal design.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.27944
- Authors: Zeyuan Yang, Jacob Krantz, Zhiheng Li, Zhenghao Peng, Shibo Zhao, Chuang Gan, Chen Feng, Yunsheng Tian
- Published: Mon, 21 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
