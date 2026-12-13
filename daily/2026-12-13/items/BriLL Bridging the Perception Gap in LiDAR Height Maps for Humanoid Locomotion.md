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
url: "https://arxiv.org/abs/2612.16671v1"
published: "2026-12-10T12:44:41Z"
age_days: 2
score: 25
created: 2026-12-13
concepts: ["世界模型", "具身智能评测与基准"]
---

# BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion

> [!summary] 这篇论文到底做了什么（基于摘要）
> BriLL 让人形机器人用车载激光雷达看地形并决定怎么走。它先把多帧点云对齐、补齐踏面，再去掉整张高度图的统一偏移，并在训练时用干净地图教编码器保留地形形状。

## 问题

走楼梯、上高台或跨缺口时，机器人要判断脚能落在哪里。仿真里好用的高度图到了真机上会变样：遮挡使踏面缺点，点云噪声扰乱局部高度，里程计漂移还会让不同时刻的点对不上。控制策略如果把这些误差当成真实台阶，就容易踩偏。

### 用一个例子理解

理解用例（非论文实验）：机器人靠近两级台阶，当前帧只扫到第二级踏面的一角。系统把此前扫到的点对齐到当前地图，用踏面结构补缺，再减去地图均值。策略结合这张相对高度图和自身运动历史，决定下一步往哪里落脚。

## 创新点或方法

BriLL 在地图和策略输入两处动手。机载建图把多帧点云拼起来，用踏面的几何结构补缺，并高频对齐位姿。送入编码器前，每个栅格减去地图均值，统一的竖直偏移就会抵消，台阶之间的高差仍在。编码器再把地图与机器人自身状态的历史合在一起。训练时，解码器从这份表示重建无噪高度图，给编码器一个保留地形形状的学习目标。部署时策略使用编码后的表示控制行走，摘要只把重建描述为训练环节，未说明干净重建目标采用什么高度参考。

### 方法如何工作

1. 把多个时刻的点云对到一致的空间参考中，让此前看到的地形填补当前视角的缺测。
2. 利用踏面结构补齐地图，再减去均值，得到保留地形高差的地图。
3. 合并地图和自身状态历史，并在训练时要求编码结果能重建干净地形，让策略输入保留可用于落脚的几何信息。
4. 部署时把编码结果交给行走策略，由策略决定如何通过眼前地形。

### 必要术语

- 高度图：在平面网格里记录各处的地面高度；为策略提供台阶、平台和缺口的空间信息。
- 本体感知：机器人对自身关节和运动状态的测量；历史记录让编码器结合地形和机器人近期的运动。
- 零样本部署：将训练好的策略直接用于目标平台；文中用同一策略在全尺寸真机上通行。

## 证据

摘要报告，仿真中以通行成功率衡量，BriLL 在五类地形上的平均成功率接近理想地图参考，但未给出具体数值和逐类差距。真机上，同一策略零样本部署到全尺寸人形机器人，报告了多种地形上的稳定通行，也包括积水和夜间低照度条件。真机部分未给出对照、试验次数或成功率，因此能确认的是报告场景中的部署表现，幅度明确的比较仅来自仿真。

## 局限

值得核查的是去均值后，策略如何判断抬脚高度。地图仍给出台阶之间的相对高差，脚离踏面有多远则需要结合机器人状态来判断。摘要同时报告了建图和策略的整体表现，各组件在真机上的独立贡献仍待核查。

- **判断**：值得读到建图接口和重建目标的定义。确认两处使用的高度参考，才能判断这套做法能否迁移到另一台机器人。

## 研究关联

如果主要误差是整张图一起升降，减均值就能直接消掉这类偏移。局部错位和缺测仍要靠对齐、补全或训练来处理。接入新传感器时，这提供了一个具体切入点：先按误差如何改变观测来选处理方法。

### 下一步读哪里

先查地图输入和重建目标各用哪个坐标系、怎样处理无效栅格。再核查实验是否分别移除了踏面补全、位姿对齐和重建训练，以及这些改动对真机落脚或通行成功率的影响。

- **概念**：世界模型 具身智能评测与基准
- **筛选分数**：25
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/BriLL Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms, and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement accuracy and locomotion stability. To this end, we propose BriLL, a perceptive locomotion framework for humanoids that combines a Height-Reference-Invariant Terrain Representation with onboard mapping. We subtract the map mean to remove uniform vertical offsets. An encoder fuses the resulting height map with proprioceptive observation history to produce a terrain representation for the policy. During training, a decoder reconstructs the noise-free height map from this representation. The onboard mapping pipeline fuses point clouds from multiple frames, combining tread-structure-guided completion with high-frequency pose alignment to improve the geometric quality of the height map. In simulation, the average success rate across the five terrain classes approaches that of the ideal-map reference. We deploy a single policy zero-shot on a full-size humanoid robot, achieving stable traversal of diverse terrains as well as reliable locomotion under challenging conditions such as water puddles and low light at night.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16671v1
- Authors: Yiwen Wang, Sicen Li, Xikun Liu, Ruiqi Yu, Linqiang Zheng, Chao Li, Jun Wu, Qiuguo Zhu
- Published: 2026-12-10T12:44:41Z
- Age days: 2

</details>
