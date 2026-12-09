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
url: "https://arxiv.org/abs/2612.10789v1"
published: "2026-12-07T10:29:56Z"
age_days: 1
score: 36
created: 2026-12-09
concepts: ["多模态基础模型", "世界模型"]
---

# Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer

> [!summary] 这篇论文到底做了什么（基于摘要）
> 这篇的相机无关导航规划器用每条相机射线的几何信息处理针孔和鱼眼画面，再让规划器考虑车辆与机器人的差异。这样就能把汽车导航数据和机器人导航数据放在一起训练。

## 问题

要用汽车数据帮机器人学导航，得处理两种差异。同一像素在不同镜头或相机安装方式下可能看向不同方向，直接混合图像会让像素位置失去统一的几何含义。车和机器人的通行方式与导航规则也不同，即使看见相同的空地，合适的路线仍可能不同。

### 用一个例子理解

理解用例（非论文实验）：输入是汽车针孔相机和机器人鱼眼相机拍到的路口。系统给图像位置附上观察方向，帮助共享模型理解两种画面中的路缘和空地。规划器再结合目标机体的信息，输出机器人可走的路线。

## 创新点或方法

原来各套相机配置自带一套图像几何，论文给现成的 3D 基础模型加入相机射线嵌入，把针孔和鱼眼图像都表示为带有观察方向的信息。训练时用混合相机和混合机体的数据，并用机体感知规划器处理导航规则差异。作者还把自动驾驶的 PDM 评分改用于机器人导航，供训练和评估迁移使用。推理时规划器为目标机器人给出路线。摘要未说明机体条件怎样输入、部署要提供哪些标定参数，以及 PDM 分数是否进入训练目标。

### 方法如何工作

1. 把不同镜头与多相机配置下的图像位置表达为相机射线，为跨镜头共享视觉模型提供几何参照。
2. 在现成 3D 基础模型中加入射线嵌入，用针孔和鱼眼数据共同训练，使模型能处理两类画面的成像差异。
3. 让规划器考虑机体差异，以便共享视觉信息后仍能为目标机器人选出适合它的路线。机体条件的具体形式摘要只说明到此。
4. 把 PDM 评分适配到机器人导航，并通过留出数据、闭环仿真和真机运行检查跨机体迁移。

### 必要术语

- 相机射线嵌入：把图像位置对应的观察射线编码成模型特征；这里为不同镜头提供共同的几何表达。
- 跨机体迁移：用一种载体的数据改善另一种载体的表现；这里检验汽车导航数据能否帮助机器人规划。
- PDM 评分：源于自动驾驶的规划评分方法；作者将它适配到机器人导航。

## 证据

摘要报告，混合机体数据训练提高了目标机器人的零样本导航表现，但未给出对照组的完整数据配比、指标分项或提升幅度。实验覆盖留出的公开机器人导航数据、未见场景中的闭环仿真，以及长距离真机测试。摘要未给出真机里程、成功率或接管次数，因此能确认作者报告了正迁移并做了真机验证，无法据此量化实地收益。

## 局限

作者把相机配置和机体导航规则列为两类障碍。要判断汽车数据究竟帮了多少，我会核查混合训练是否做了数据量匹配，以及更换镜头、安装位姿和更换机体是否被分开测试。闭环仿真中的收益和长距离真机上的收益需要分别看。

- **判断**：值得读到相机几何接口、机体条件和数据配比消融，这三处决定正迁移能否归因于作者的设计。

## 研究关联

合并不同平台的数据时，可以先区分哪些信息能共享、哪些决策仍由平台决定。镜头差异有明确几何时，可以让模型共享对空间的理解，再把可通过性和走哪条路线留给带机体条件的规划器。这个思路适合数据源差异能用标定或平台信息表达的场景。

### 下一步读哪里

先看相机射线是否编码了镜头内参与相机安装位姿，以及推理时如何提供这些信息。再看规划器如何表示机体差异、PDM 改了哪些评分项，并核查混合训练的对照是否匹配数据规模、真机测试如何计量路线完成和人工干预。

- **概念**：多模态基础模型 世界模型
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

We propose a camera-agnostic robot navigation planner that leverages cross-embodiment transfer from vehicle navigation data. The dependence on camera rig and embodiment-specific navigation rules blocks data scaling by combining multiple navigation data collections into a single large-scale training dataset. We unify multi-view camera rigs into a single foundational camera model and devise embodiment-aware planner to tackle bottleneck on the data scaling. To unify camera rig, we augment off-the-shelf 3D foundation model with camera-ray embeddings within the navigation planner and train the resulting model using both pinhole and fisheye camera data. Furthermore, to training and evaluate cross-embodiment transfer on the robot domain, we adapt Predictive Driver Model (PDM) score for autonomous vehicle driving into robot navigation. We quantitatively demonstrate positive car-to-robot embodiment transfer by showing that training with heterogeneous embodiment data improves zero-shot navigation performance on the target robot. The proposed model is trained on publicly available heterogeneous embodied navigation datasets and evaluated on held-out public robot navigation datasets as well as in closed-loop simulations with unseen scenarios. We further validate the proposed navigation planner through long-range real-world experiments.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.10789v1
- Authors: Chanuk Yang, Joochan Kim, Tackgeun You, Hwasup Lim
- Published: 2026-12-07T10:29:56Z
- Age days: 1

</details>
