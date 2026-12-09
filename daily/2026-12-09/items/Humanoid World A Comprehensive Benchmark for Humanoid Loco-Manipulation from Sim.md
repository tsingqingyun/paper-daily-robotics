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
url: "https://arxiv.org/abs/2612.11498v1"
published: "2026-12-07T17:05:02Z"
age_days: 1
score: 44
created: 2026-12-09
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "Sim2Real", "具身智能评测与基准"]
---

# Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Humanoid World 用真实房间的扫描和经过物理校验的物体搭出仿真环境，让人形机器人练习边走边操作。Humanoid Composer 把任务拆成可逐段验证的动作，生成训练示范，也让长任务可以按阶段检查。

## 问题

人形机器人开柜门时，脚下要站稳，躯干要够得到门，手还要与把手正确接触。遥操作得实时演示这些配合，换身高或手型又要适配。既有仿真基准多靠建模资产拼场景，外观和尺度与实际部署空间有差异，物体也多是刚体或带关节的物体，较少检验换房间后还能否完成同一任务。[S3](https://arxiv.org/html/2612.11498v1#S1.p1.1)[S4](https://arxiv.org/html/2612.11498v1#S1.p2.1)

### 用一个例子理解

理解用例（非论文实验）：给机器人一个办公室场景和把文件盒送上前台的目标。先逐段验证抓起、持盒转弯和放到台面，再用通过的轨迹训练策略。测试时若盒子已抓稳却在拐弯时掉落，输出是整项失败，同时记录它完成了抓取。

## 创新点或方法

作者用 LiDAR 定房间的实际尺度，用 3D Gaussian Splatting 还原外观，再把可动道具单独建成物理资产，按实物校准尺寸、质量和接触参数。Humanoid Composer 写出分阶段的操作程序，在仿真中逐段验证并复用已验证的技能。训练时，策略从这些示范学机器人视角图像和本体状态到身体、手部指令的映射。部署时由训练后的策略出动作。任务用物体状态定义，换机型可以调整可达摆位、初始状态和时限，两台机器各用自己的动作空间。[S6](https://arxiv.org/html/2612.11498v1#S1.tab1.12)[S9](https://arxiv.org/html/2612.11498v1#S1.I1.i3)[S15](https://arxiv.org/html/2612.11498v1#S3.SS2.p1.1)[S16](https://arxiv.org/html/2612.11498v1#S3.SS3.p1.1)[S28](https://arxiv.org/html/2612.11498v1#S5.SS1.p1.1)

### 方法如何工作

1. 从同步扫描和图像得到房间的尺度与外观，为走位、碰撞和视觉输入提供对应的场景。
2. 把任务物体做成独立的仿真资产，用实物尺寸和参考交互调参数，再验证接触后的物体反应。
3. 把整项操作拆成顺序阶段，通过物理测试后保存示范，使可复用的动作和阶段完成条件都能被检查。
4. 用示范训练策略，再用固定策略测试换房间，或部署到对应真机，观察最终完成率和最先中断的阶段。

### 必要术语

- 全身移动操作：走路、维持姿态和用手操作需要一起协调；在本文中决定了基础任务也会考验身体控制。
- 阶段进度：从开头连续完成的阶段占比，在首次阶段失败时截断；在本文中用于定位长任务的中断点。
- 零样本真机迁移：仿真训练后直接上真机，省去任务专用真机示范；在本文中用来检验基础交互可直接迁移到什么程度。

## 证据

标准仿真对比六种策略、十项任务，每个策略和任务组合跑 50 次，成功率按是否在时限内达到目标计算。[S20](https://arxiv.org/html/2612.11498v1#S3.SS5.p1.1)[S25](https://arxiv.org/html/2612.11498v1#S5.T3.5.1) [S26](https://arxiv.org/html/2612.11498v1#S5.T3.6) [S27](https://arxiv.org/html/2612.11498v1#S5.p1.1) [S28](https://arxiv.org/html/2612.11498v1#S5.SS1.p1.1) [S29](https://arxiv.org/html/2612.11498v1#S5.SS1.p2.1) H2 双手开瓶中，ACT 达 78%，两个 VLA 和 Fast-WAM 为 10%–42%。搬篮子的六种策略换到未见仿真场景后均为 0%。[S25](https://arxiv.org/html/2612.11498v1#S5.T3.5.1)[S32](https://arxiv.org/html/2612.11498v1#S5.T4.5) 最长的跨房间任务里，两种 VLA 各只完成 2/50 次。真机 G1 上，两种 VLA 零样本迁移到三项基础任务，脚踏桶投放则在用十条真机示范微调后成功。[S7](https://arxiv.org/html/2612.11498v1#S1.tab1.13)

## 局限

作者展示的真机迁移限于 G1 和所测任务。[S7](https://arxiv.org/html/2612.11498v1#S1.tab1.13)[S23](https://arxiv.org/html/2612.11498v1#S3.SS5.p4.1)[S27](https://arxiv.org/html/2612.11498v1#S5.p1.1) 我会核查是否有分别改变场景重建、物体动力学和示范质量的受控对比。现有迁移结果说明整套流程在部分任务上可用，各环节贡献多大仍待区分。

- **判断**：值得读到评测协议和跨房间任务的阶段结果，尤其是看同一个完成率如何掩盖不同的失误位置。

## 研究关联

对长任务，可以把成功条件写成一串可观测的物体状态，同时报告整项成功率和首次失败前的进度。这样两个终点成绩相同的策略，也能按各自卡在抓取、搬运还是放置来选下一轮要补的数据。

### 下一步读哪里

先用 [S15](https://arxiv.org/html/2612.11498v1#S3.SS2.p1.1) 看物理资产如何通过实测和执行校验，再用 [S16](https://arxiv.org/html/2612.11498v1#S3.SS3.p1.1) 看换机型时哪些任务条件会调整。对照 [S20](https://arxiv.org/html/2612.11498v1#S3.SS5.p1.1)[S23](https://arxiv.org/html/2612.11498v1#S3.SS5.p4.1) 核查阶段失败如何判定，以及仿真与真机的成功率、一致性和绝对差值各是多少。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 Sim2Real 具身智能评测与基准
- **筛选分数**：44
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.11498v1
- 获取时间：2026-12-09T00:12:46.168864+00:00
- [S1] [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World · 正文段落 1](https://arxiv.org/html/2612.11498v1#abstract1.1)
- [S2] [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World · 正文段落 2](https://arxiv.org/html/2612.11498v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.11498v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.11498v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.11498v1#S1.tab1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.11498v1#S1.tab1.12)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.11498v1#S1.tab1.13)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.11498v1#S1.I1.i1)
- [S9] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.11498v1#S1.I1.i3)
- [S10] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.11498v1#S1.I1.i4)
- [S11] [2 Related Work · 正文段落 13](https://arxiv.org/html/2612.11498v1#S2.p1.1)
- [S12] [2 Related Work · 正文段落 14](https://arxiv.org/html/2612.11498v1#S2.p2.1)
- [S13] [3.1 Real-to-Sim Scene Reconstruction · 正文段落 15](https://arxiv.org/html/2612.11498v1#S3.SS1.p1.1)
- [S14] [3.1 Real-to-Sim Scene Reconstruction · 正文段落 16](https://arxiv.org/html/2612.11498v1#S3.F2)
- [S15] [3.2 Interactive Assets · 正文段落 20](https://arxiv.org/html/2612.11498v1#S3.SS2.p1.1)
- [S16] [3.3 Cross-Embodiment Humanoids · 正文段落 21](https://arxiv.org/html/2612.11498v1#S3.SS3.p1.1)
- [S17] [3.3 Cross-Embodiment Humanoids · 正文段落 22](https://arxiv.org/html/2612.11498v1#S3.F4)
- [S18] [3.3 Cross-Embodiment Humanoids · 正文段落 23](https://arxiv.org/html/2612.11498v1#S3.T2)
- [S19] [3.3 Cross-Embodiment Humanoids · 正文段落 24](https://arxiv.org/html/2612.11498v1#S3.T2.5)
- [S20] [3.5 Evaluation Protocol · 正文段落 31](https://arxiv.org/html/2612.11498v1#S3.SS5.p1.1)
- [S21] [3.5 Evaluation Protocol · 正文段落 32](https://arxiv.org/html/2612.11498v1#S3.SS5.p2.1)
- [S22] [3.5 Evaluation Protocol · 正文段落 33](https://arxiv.org/html/2612.11498v1#S3.SS5.p3.1)
- [S23] [3.5 Evaluation Protocol · 正文段落 34](https://arxiv.org/html/2612.11498v1#S3.SS5.p4.1)
- [S24] [5 Experiments · 正文段落 40](https://arxiv.org/html/2612.11498v1#S5.T3)
- [S25] [5 Experiments · 正文段落 41](https://arxiv.org/html/2612.11498v1#S5.T3.5.1)
- [S26] [5 Experiments · 正文段落 42](https://arxiv.org/html/2612.11498v1#S5.T3.6)
- [S27] [5 Experiments · 正文段落 43](https://arxiv.org/html/2612.11498v1#S5.p1.1)
- [S28] [5.1 Experimental Setup · 正文段落 44](https://arxiv.org/html/2612.11498v1#S5.SS1.p1.1)
- [S29] [5.1 Experimental Setup · 正文段落 45](https://arxiv.org/html/2612.11498v1#S5.SS1.p2.1)
- [S30] [5.1 Experimental Setup · 正文段落 46](https://arxiv.org/html/2612.11498v1#S5.SS1.p3.1)
- [S31] [5.1 Experimental Setup · 正文段落 47](https://arxiv.org/html/2612.11498v1#S5.T4)
- [S32] [5.1 Experimental Setup · 正文段落 48](https://arxiv.org/html/2612.11498v1#S5.T4.5)
- [S33] [B.3 Task Suite · 正文段落 91](https://arxiv.org/html/2612.11498v1#A2.F10)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/Humanoid World A Comprehensive Benchmark for Humanoid Loco-Manipulation from Sim.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body loco-manipulation and dexterous manipulation. Specifically, we reconstruct 50 scenes from real-world homes, hotels, restaurants, and offices with LiDAR and 3D Gaussian Splatting, and a coding agent builds 1K physically validated assets spanning rigid, articulated, deformable, granular, and liquid interactions. A coding agent also generates demonstrations in these scenes, physically verifying each stage and reusing validated skills across tasks and embodiments. The benchmark provides 100 tasks for multiple humanoids, including 40 foundational interaction, 20 dexterous manipulation, and 40 long-horizon compositional tasks, and supports within-scene, cross-scene, and sim-to-real evaluation. On Humanoid World, representative imitation-learning policies, vision-language-action models, and world action models struggle with long-horizon execution and dexterous manipulation and achieve limited success in unseen scenes. On the real Unitree G1, policies trained in simulation transfer zero-shot to foundational interaction tasks, whereas long-horizon compositional tasks require few-shot fine-tuning on real demonstrations for deployment.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.11498v1
- Authors: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang
- Published: 2026-12-07T17:05:02Z
- Age days: 1

</details>
