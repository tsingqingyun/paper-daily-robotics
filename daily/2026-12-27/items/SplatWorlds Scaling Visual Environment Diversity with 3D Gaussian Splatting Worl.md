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
url: "https://arxiv.org/abs/2612.40948v1"
published: "2026-12-24T13:06:26Z"
age_days: 2
score: 42
created: 2026-12-27
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> SplatWorlds 让机器人只在物理仿真里做一次成功操作，再把这段操作放进许多不同的三维场景。它保留原来的动作标签，只重新生成机器人看到的环境，从而低成本增加训练画面的多样性。

## 问题

在同一张桌子上采集再多抓取轨迹，机器人也可能一换房间就失手。真机换场地采集很贵，传统仿真画面与现实有差距，逐个重建真实房间又需要人工拍摄。用视频生成模型逐段重画操作，则难以复用已有结果，还可能让不同相机看到互相矛盾的画面。

### 用一个例子理解

理解用例（非论文实验）：输入一段机械臂把苹果放进碗里的成功仿真轨迹。保留机械臂、苹果和碗的逐帧运动，用相机参数分别渲染厨房、餐厅和办公室背景，最终得到多段画面不同、动作标签相同的训练样本。

## 创新点或方法

关键观察是，只要桌面和交互物体的物理条件保持一致，墙壁、家具等静态背景就可以独立改变。SplatWorlds 先生成三维场景，找到可用桌面并对齐机器人工作区。再用 Isaac Sim 计算碰撞和接触，保存成功操作的前景、相机参数及动作标签。离线阶段从各相机视角重新渲染新背景，合成训练图像。训练完成后由策略直接根据观测输出关节动作，仿真评测时由策略接替原来的运动规划器。[S18](https://arxiv.org/html/2612.40948v1#S3.SS1.p3.1) [S19](https://arxiv.org/html/2612.40948v1#S3.SS1.p4.1) [S20](https://arxiv.org/html/2612.40948v1#S3.SS2.SSS0.Px3.p1.1) [S21](https://arxiv.org/html/2612.40948v1#S3.SS3.p1.1) [S22](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px1.p1.1) [S23](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px2.p1.1) [S24](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px3.p1.1) [S25](https://arxiv.org/html/2612.40948v1#S3.SS4.p1.1)[S39](https://arxiv.org/html/2612.40948v1#S2.SS2a.p1.1)

### 方法如何工作

1. 从生成的三维房间中找出可用桌面和操作方向，建立可重复使用的环境集合。
2. 对齐物理模型和视觉模型，让规划器执行动作，由仿真器计算真实接触过程。
3. 筛选成功轨迹，保存机器人状态、动作、前景透明度和相机参数，供后续重复使用。
4. 按原相机位置渲染不同环境，再叠加原有前景，使多个视角共享同一套三维背景。
5. 用合成数据或混合真机数据训练策略，在未见环境中让策略自行执行并统计成功率。

### 必要术语

- 3D Gaussian Splatting（3DGS）：用大量带颜色和透明度的三维高斯表示场景；允许从多个相机位置快速渲染同一个环境。
- 交互种子：一段已经成功执行的操作及其配套记录；它提供可以反复复用的前景运动和动作标签。
- 边际生成成本：已有场景和种子之后，再增加一条样本的代价；论文的主要速度优势来自这个阶段。

## 证据

作者从 500 个场景得到 1,116 个操作环境[S20](https://arxiv.org/html/2612.40948v1#S3.SS2.SSS0.Px3.p1.1)。单张 H20 上，离线重组每条样本用时 3.2 秒，相对 Cosmos 3 的边际加速为 2,076.8 倍[S11](https://arxiv.org/html/2612.40948v1#S1.p6.1)[S28](https://arxiv.org/html/2612.40948v1#S4.T1.1)。四类陌生环境的仿真基准中，π₀.₅ 平均成功率为 82.7%，最佳 RoboSplat 设置为 72.4%（摘要）。在三个陌生真实环境中，每任务使用 50 条真机示范时成功率为 72.2%，再加入 900 条 SplatWorlds 合成轨迹后为 91.1%，混入 RoboSplat 数据则为 77.8%[S30](https://arxiv.org/html/2612.40948v1#S4.SS6.p1.1) [S31](https://arxiv.org/html/2612.40948v1#S4.SS6.p2.1) [S32](https://arxiv.org/html/2612.40948v1#S4.T6.1) [S33](https://arxiv.org/html/2612.40948v1#S4.T6) [S34](https://arxiv.org/html/2612.40948v1#S4.F5) [S35](https://arxiv.org/html/2612.40948v1#S4.SS6.p3.1)。

## 局限

纯合成训练的真机成功率只有 18.9%，递瓶和叠方块均未成功。作者推测抓取偏差、接触和释放动力学差异是原因，现有结果不能单独确认这一因果解释[S35](https://arxiv.org/html/2612.40948v1#S4.SS6.p3.1) [S36](https://arxiv.org/html/2612.40948v1#S4.SS6.p4.1)。另外，千倍加速只计算新增样本的重组成本，生成场景和采集种子仍有前期开销。

- **判断**：值得精读数据生成流程和真机混合训练结果，尤其适合判断增加视觉多样性能够解决哪些错误、哪些仍需真实交互数据。

## 研究关联

如果已有一批可靠动作，但机器人换背景就失败，可以优先复用轨迹、增加观察条件。这样还能设计更干净的实验，在动作标签不变时检验策略是否依赖桌面纹理、房间布局等无关线索。

### 下一步读哪里

先读 [S22](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px1.p1.1) [S23](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px2.p1.1) [S24](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px3.p1.1) [S25](https://arxiv.org/html/2612.40948v1#S3.SS4.p1.1)，检查前景、碰撞模型和桌面如何对齐。再看 [S28](https://arxiv.org/html/2612.40948v1#S4.T1.1)[S32](https://arxiv.org/html/2612.40948v1#S4.T6.1)[S40](https://arxiv.org/html/2612.40948v1#S3.SS2a.p1.1)，分别核算完整生成成本、真机收益，以及换用另一种渲染器后优势是否保留。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：42
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.40948v1
- 获取时间：2026-12-27T02:30:22.719057+00:00
- [S1] [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation · 正文段落 1](https://arxiv.org/html/2612.40948v1#abstract1.1)
- [S2] [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation · 正文段落 2](https://arxiv.org/html/2612.40948v1#p1.1)
- [S3] [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation · 正文段落 3](https://arxiv.org/html/2612.40948v1#p1.2)
- [S4] [SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation · 正文段落 4](https://arxiv.org/html/2612.40948v1#p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.40948v1#S1.p1.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.40948v1#S1.F1)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.40948v1#S1.p2.1)
- [S8] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.40948v1#S1.p3.1)
- [S9] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.40948v1#S1.p4.1)
- [S10] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.40948v1#S1.p5.1)
- [S11] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.40948v1#S1.p6.1)
- [S12] [1 Introduction · 正文段落 14](https://arxiv.org/html/2612.40948v1#S1.I1.i2)
- [S13] [2.1 World Models for Robotics · 正文段落 16](https://arxiv.org/html/2612.40948v1#S2.SS1.p1.1)
- [S14] [2.2 Real2Sim · 正文段落 17](https://arxiv.org/html/2612.40948v1#S2.SS2.p1.1)
- [S15] [2.3 Robot Data Synthesis · 正文段落 18](https://arxiv.org/html/2612.40948v1#S2.SS3.p1.1)
- [S16] [2.3 Robot Data Synthesis · 正文段落 19](https://arxiv.org/html/2612.40948v1#S2.F2)
- [S17] [3.1 Overview · 正文段落 22](https://arxiv.org/html/2612.40948v1#S3.SS1.p1.2)
- [S18] [3.1 Overview · 正文段落 24](https://arxiv.org/html/2612.40948v1#S3.SS1.p3.1)
- [S19] [3.1 Overview · 正文段落 25](https://arxiv.org/html/2612.40948v1#S3.SS1.p4.1)
- [S20] [Reusable environment pool. · 正文段落 30](https://arxiv.org/html/2612.40948v1#S3.SS2.SSS0.Px3.p1.1)
- [S21] [3.3 Online Data Collection · 正文段落 31](https://arxiv.org/html/2612.40948v1#S3.SS3.p1.1)
- [S22] [Decoupled physical and visual representations. · 正文段落 32](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px1.p1.1)
- [S23] [Physics simulation and motion planning. · 正文段落 33](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px2.p1.1)
- [S24] [Reusable interaction seeds. · 正文段落 34](https://arxiv.org/html/2612.40948v1#S3.SS3.SSS0.Px3.p1.1)
- [S25] [3.4 Offline Environment Scaling · 正文段落 37](https://arxiv.org/html/2612.40948v1#S3.SS4.p1.1)
- [S26] [Environment recomposition. · 正文段落 43](https://arxiv.org/html/2612.40948v1#S3.F3)
- [S27] [4.2 Data Generation Efficiency · 正文段落 53](https://arxiv.org/html/2612.40948v1#S4.SS2.p1.1)
- [S28] [4.2 Data Generation Efficiency · 正文段落 54](https://arxiv.org/html/2612.40948v1#S4.T1.1)
- [S29] [4.2 Data Generation Efficiency · 正文段落 59](https://arxiv.org/html/2612.40948v1#S4.F4)
- [S30] [4.6 Real-World Evaluation · 正文段落 75](https://arxiv.org/html/2612.40948v1#S4.SS6.p1.1)
- [S31] [4.6 Real-World Evaluation · 正文段落 76](https://arxiv.org/html/2612.40948v1#S4.SS6.p2.1)
- [S32] [4.6 Real-World Evaluation · 正文段落 77](https://arxiv.org/html/2612.40948v1#S4.T6.1)
- [S33] [4.6 Real-World Evaluation · 正文段落 78](https://arxiv.org/html/2612.40948v1#S4.T6)
- [S34] [4.6 Real-World Evaluation · 正文段落 79](https://arxiv.org/html/2612.40948v1#S4.F5)
- [S35] [4.6 Real-World Evaluation · 正文段落 80](https://arxiv.org/html/2612.40948v1#S4.SS6.p3.1)
- [S36] [4.6 Real-World Evaluation · 正文段落 81](https://arxiv.org/html/2612.40948v1#S4.SS6.p4.1)
- [S37] [5 Conclusion · 正文段落 82](https://arxiv.org/html/2612.40948v1#S5.p1.1)
- [S38] [B.1 Simulation and Task Settings · 正文段落 108](https://arxiv.org/html/2612.40948v1#S2.T9.fig1)
- [S39] [B.2 Policy Training Details · 正文段落 112](https://arxiv.org/html/2612.40948v1#S2.SS2a.p1.1)
- [S40] [C.2 Independent Rendering Evaluation · 正文段落 120](https://arxiv.org/html/2612.40948v1#S3.SS2a.p1.1)
- [S41] [C.2 Independent Rendering Evaluation · 正文段落 121](https://arxiv.org/html/2612.40948v1#S3.T11.1)
- [S42] [C.2 Independent Rendering Evaluation · 正文段落 122](https://arxiv.org/html/2612.40948v1#S3.T11)
- [S43] [C.4 Difix Ablation · 正文段落 129](https://arxiv.org/html/2612.40948v1#S3.SS4a.p1.1)
- [S44] [C.4 Difix Ablation · 正文段落 130](https://arxiv.org/html/2612.40948v1#S3.SS4a.p2.p1.1)
- [S45] [C.4 Difix Ablation · 正文段落 131](https://arxiv.org/html/2612.40948v1#S3.T13)
- [S46] [C.6 Training Variability · 正文段落 137](https://arxiv.org/html/2612.40948v1#S3.SS6.p1.1)
- [S47] [C.6 Training Variability · 正文段落 138](https://arxiv.org/html/2612.40948v1#S3.SS3a.p6.1)
- [S48] [C.6 Training Variability · 正文段落 139](https://arxiv.org/html/2612.40948v1#S3.T16)
- [S49] [C.7 Task-Specific Cross-Source Results · 正文段落 141](https://arxiv.org/html/2612.40948v1#S3.SS7.p2.p1.1)
- [S50] [C.7 Task-Specific Cross-Source Results · 正文段落 142](https://arxiv.org/html/2612.40948v1#S3.T17)
- [S51] [C.7 Task-Specific Cross-Source Results · 正文段落 143](https://arxiv.org/html/2612.40948v1#S3.SS7.p2.p2.1)
- [S52] [C.7 Task-Specific Cross-Source Results · 正文段落 144](https://arxiv.org/html/2612.40948v1#S3.T18)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/SplatWorlds Scaling Visual Environment Diversity with 3D Gaussian Splatting Worl.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency. We introduce SplatWorlds, a generative robot data engine built on 3D Gaussian Splatting (3DGS) world model that efficiently scales visual environment diversity. Our key insight is to decouple static visual environments from dynamic robot-object interactions. SplatWorlds automatically generates diverse and visually realistic 3DGS scenes, converts them into robot manipulation environments, collects physics-grounded interaction seeds once, and reuses them across multiple environments through low-cost offline environment recomposition. On a single H20 GPU, offline recomposition takes 3.2 seconds per sample, providing a $2{,}076.8\times$ marginal speedup over the 2D world model Cosmos 3. Moreover, we construct SplatWorlds-1K with 1,116 3DGS manipulation environments for diverse robot data synthesis, and SplatWorlds-Benchmark for policy evaluation across four unseen environment sources. Across these environments, $π_{0.5}$ trained on SplatWorlds data achieves an average success rate of 82.7%, compared with 72.4% for the best RoboSplat setting. When combined with limited real-world data, SplatWorlds further improves the real-world success rate of $π_{0.5}$ from 72.2% to 91.1%. These results demonstrate efficient scaling of environment diversity and improved cross-environment generalization.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40948v1
- Authors: Wenzhi He, Yang Li
- Published: 2026-12-24T13:06:26Z
- Age days: 2

</details>
