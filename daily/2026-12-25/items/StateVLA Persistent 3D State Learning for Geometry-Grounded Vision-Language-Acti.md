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
url: "https://arxiv.org/abs/2612.34336"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 38
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> StateVLA 让机器人从看懂指令到决定机械臂怎么动，始终能使用物体的真实三维位置和方向。它把任务含义与空间几何分开表示，再从整个工作空间逐步缩小到抓取点附近，算出末端姿态。

## 问题

机器人听懂“拿起杯子”以后，还要知道杯子离自己多远、把手朝哪边、夹爪应该怎样靠近。已有一些三维 VLA 虽然输入点云，却主要用它生成多视角图片，后续推理又回到图像特征。这样一来，原本已经测得的空间关系，到了动作预测阶段还需要从图像中重新推断。

### 用一个例子理解

理解用例（非论文实验）：输入多视角图像、深度和“抓住水壶把手”的指令。模型先在三维场景中找到把手，再根据附近点的分布估计夹爪朝向，输出目标位置和姿态。水壶转动后，任务含义保持不变，抓取姿态随之调整。

## 创新点或方法

StateVLA 把视觉语言特征放回融合后的三维点云，让每个位置同时携带语义和几何信息。巧妙之处在于区分两种变化规律。换相机角度，任务含义应该保持稳定。物体发生旋转或平移，与之相关的抓取位置和方向则应该跟着变。模型分别表示这两部分，推理时先在全局点云中定位动作目标，再利用附近几何细化末端姿态。摘要介绍了表示和解码方式，未说明具体训练损失、监督来源及各部分如何联合训练。

### 方法如何工作

1. 把多台相机的彩色和深度观测对齐，融合成带实际空间尺度的点云，为后续动作提供统一坐标。
2. 把视觉语言特征附着到对应的三维点，并补充不同尺度的几何结构，使模型能同时识别目标和理解形状。
3. 将任务表示与几何表示分开，使换视角时任务判断保持稳定，空间变换时几何信息按相应规律变化。
4. 先从全局空间确定动作路点，再检查路点附近的几何结构，细化机械臂末端的位置与方向。

### 必要术语

- 度量几何：带有实际距离和尺度的空间信息；让机器人能把目标位置用于运动计算。
- SE(3) 等变性：物体平移或旋转时，相关表示也按对应规律变化；用于维持空间表示和动作目标之间的一致性。
- 路点：机械臂运动过程中需要到达的目标位置；本文用它确定进一步分析局部几何的区域。

## 证据

摘要称，在三个基准和真机部署中取得了新的最高成功率，对视角变化和未见任务也表现得更好。给出的材料没有列出基准名称、成功率、对照方法或真机试验次数，因此可以了解作者报告的改善方向，还无法判断改善幅度，以及哪项设计贡献最大。

## 局限

方法明确依赖经过标定的多视角 RGB-D 观测。实际部署时，我最想确认标定误差和深度缺失会怎样影响抓取。另一个容易误读的地方是，摘要中的“持续”指三维信息贯穿策略推理，尚不能据此认定它具备跨时间的场景记忆。

- **判断**：值得细读表示分解和动作解码部分，尤其适合用来理解三维感知怎样真正进入机械臂控制。

## 研究关联

如果机器人能够正确识别目标，却经常在换视角后抓偏，值得先检查深度和坐标信息在哪一步被丢掉。尤其在已有标定相机的环境中，可以尝试让目标定位和姿态估计共用同一份三维表示。

### 下一步读哪里

我会先检查语义特征如何对应到三维点，再看几何等变性由网络结构保证还是通过训练学得。实验部分重点寻找去掉表示分解、局部姿态细化后的对照，以及视角变化和物体运动分别如何测试。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/StateVLA Persistent 3D State Learning for Geometry-Grounded Vision-Language-Acti.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.34336v2 Announce Type: replace Abstract: Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render multi-view images, after which reasoning proceeds over RGB tokens, leaving a geometry bottleneck between 3D perception and action prediction. We propose StateVLA, a geometry-grounded VLA model that bridges this gap with a persistent 3D state interface. From calibrated multi-view RGB-D observations, StateVLA lifts vision-language features onto a fused point cloud and enriches them with hierarchical geometric structure. Semantics therefore remain attached to their metric supports. Since task identity and scene geometry transform differently under camera and object motion, this state is factorized into camera-invariant task tokens and an SE(3)-equivariant geometric field, enabling robust task identification and transformation-consistent action grounding. A coarse-to-fine point-action decoder then grounds the target in the global metric workspace and refines the end-effector pose from waypoint-centered geometry. As a result, where to act and how to act follow from a single geometric representation rather than from image-plane projection. StateVLA establishes new state-of-the-art success rates across three benchmarks and real-robot deployment, improving robustness to viewpoint changes and generalization to unseen tasks. Code is available at https://github.com/peacelwh/StateVLA.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.34336
- Authors: Wenhao Li, Changfeng Sun, Yuhao Wei, Liang Han, Yilong Yin, Liqiang Nie
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
