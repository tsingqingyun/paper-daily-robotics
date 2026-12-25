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
url: "https://arxiv.org/abs/2606.28049"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# AirGroundBench: How Well Do Multimodal Large Language Models Perceive, Align, Reason, and Act in Air-Ground Embodied Environments?

> [!summary] 这篇论文到底做了什么（基于摘要）
> AirGroundBench 检验多模态模型能否把无人机俯视图和地面视角中的同一地点、同一物体认出来，再利用两边的信息指挥行动。它把跨视角认物、空间推理和实际导航分开考，方便定位协作在哪一步出了错。

## 问题

无人机能看到整片区域，地面机器人能看清附近细节，但同一辆车从空中看可能只有车顶，从地面看却只剩侧面。两边还可能使用不同的方向参照，受到不同遮挡。单独测试俯视识别或地面导航，很难判断模型能否把空中发现的目标正确交给地面机器人。

### 用一个例子理解

理解用例（非论文实验）无人机看到仓库北侧有两辆白车，目标在靠近出口的那辆旁边。地面机器人只能看到一辆车和半扇门。模型需要根据门、车和仓库的相对位置认出眼前是哪辆车，再按机器人的朝向给出转弯指令，并根据下一帧画面修正路线。

## 创新点或方法

作者把同步的空中和地面观测配成组，用物体身份、坐标和几何标注建立可核对的对应关系。评测时，一部分任务让模型回答画面中有什么、两边看到的是不是同一物体、目标位于什么方向，另一部分要求模型根据指令持续导航，行动后再看新的观测。训练方面，作者还用这些数据微调 Qwen3.5 和 LLaVA-OneVision，考察学到的能力能否带到其他测试。摘要未说明微调使用了哪些任务组合，也未说明导航时如何向模型提供两端信息。

### 方法如何工作

1. 同步采集空中和地面观测，让两端记录同一时刻的环境，减少时间变化造成的歧义。
2. 给物体标注身份、位置与几何关系，为跨视角匹配和空间判断提供可核对的答案。
3. 围绕配对观测设置不同类型的问题，分别检验模型能否识别、匹配和推断位置。
4. 让模型在导航中根据新观测继续行动，检查前面的判断能否转化为连续决策。
5. 用基准数据微调两个模型，再检查域内、外部基准和真实观测上的表现，考察所学能力的适用范围。

### 必要术语

- 跨智能体对齐：确认不同平台看到的目标和位置如何对应；本文用它检查空中信息能否被地面一端正确理解。
- 参考系：描述位置和方向时采用的原点与朝向；本文涉及从空中地图方向转换到地面机器人自身方向的困难。
- 闭环视觉语言导航（VLN）：根据语言指令和不断更新的画面边走边决策；本文用它检验模型的空间判断能否指导实际行动。

## 证据

据摘要，数据覆盖 13 个仿真和真实场景、20 种协作配置，共有 1,221 组同步观测、超过 4.6 万道视觉问答题，以及覆盖 10 项任务的 115 条闭环视觉语言导航轨迹。作者评测了超过 20 个模型，报告跨端对齐、推理和行动仍有明显困难。两个微调模型在域内有所改善，在外部基准与真实观测上也显示出迁移迹象。摘要没有列出各项得分、提升幅度或仿真与真实数据的占比。

## 局限

真实观测上的迁移和真实机器人完成闭环导航是两种证据，摘要没有交代真实环境中的闭环测试范围。我还会核查训练与测试是否按场景隔离，因为同一组观测可以衍生许多相关问题，题目数量难以代表独立场景的多样性。

- **判断**：做多视角评测时值得精读标注和数据划分方案，判断模型能力时则应优先看分项成绩与闭环轨迹，单看问答总分很难说明协作水平。

## 研究关联

设计多视角协作测试时，可以围绕同一个目标连续追问，模型能否认出它、能否换算方向、能否走到那里。这样即使最终导航失败，也有机会判断该优先改进目标匹配还是方向推理。

### 下一步读哪里

先看同一物体在两个视角中的身份如何标注，以及坐标和朝向信息是否提供给模型。再查单视角与双视角的对照、按场景划分的迁移结果，以及导航失败能否追溯到具体的对齐错误。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/AirGroundBench How Well Do Multimodal Large Language Models Perceive, Align, Rea.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2606.28049v2 Announce Type: replace Abstract: Air-ground embodied systems combine global aerial coverage with local ground-level sensing and interaction, providing complementary information for search and rescue, disaster response, infrastructure inspection, and autonomous navigation. However, integrating heterogeneous observations under large viewpoint changes, scale gaps, asymmetric occlusions, and inconsistent reference frames remains challenging for MLLMs. Existing benchmarks often evaluate platforms, views, or capabilities in isolation. To address this gap, we introduce AirGroundBench, a dataset and benchmark for evaluating perception, cross-agent alignment, spatial reasoning, and embodied action in heterogeneous air-ground environments. It contains 13 simulated and real-world scenarios, 20 collaboration configurations, 1,221 synchronized aerial-ground observations, over 46K VQA questions, and 115 closed-loop VLN trajectories across 10 tasks. Structured object identities, coordinates, and geometric annotations support fine-grained analysis. Evaluations of over 20 proprietary, open-source, and spatial reasoning-oriented MLLMs reveal substantial challenges in alignment, reasoning, and action. Fine-tuning Qwen3.5 and LLaVA-OneVision improves in-domain performance and shows promising transfer to external benchmarks and real-world observations, highlighting the value of AirGroundBench for evaluation and capability learning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2606.28049
- Authors: Haotian Li, Yida Wang, Leyuan Wang, XI Ren, Jinshan Lai, Keyang Wang, Zonghao Guo, Qiang Ma, Jianwei Hu, Liuyu Xiang
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
