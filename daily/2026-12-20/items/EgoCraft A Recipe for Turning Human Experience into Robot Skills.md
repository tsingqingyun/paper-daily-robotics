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
url: "https://arxiv.org/abs/2612.29351v1"
published: "2026-12-17T18:38:59Z"
age_days: 2
score: 39
created: 2026-12-20
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# EgoCraft: A Recipe for Turning Human Experience into Robot Skills

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> EgoCraft 把人类第一视角视频拆成三种教材，分别教机器人手怎么动、画面接下来怎么变、东西在哪里。手腕轨迹不可靠的视频仍然能教后两项。

## 问题

遥操作采集受机器人数量和场地限制，人戴着相机却能记录大量日常操作。麻烦在于，人转头会改变画面，人手和机械夹爪的动作也不同。直接模仿估算出来的人手动作可能学错，只学习视觉特征又没有明确的运动目标。[S6](https://arxiv.org/html/2612.29351v1#S1.p1.1) [S7](https://arxiv.org/html/2612.29351v1#S1.p2.1) [S8](https://arxiv.org/html/2612.29351v1#S1.p3.1) [S9](https://arxiv.org/html/2612.29351v1#S1.p4.1)[S15](https://arxiv.org/html/2612.29351v1#S2.SS1.p1.1)

### 用一个例子理解

理解用例（非论文实验）：一段视频拍到人把马克杯放上架子，手指被杯身遮住。系统可以生成关于杯子位置的问答，并用后续画面教模型预测杯子上移。若手腕轨迹也不可靠，就跳过动作监督，夹爪怎样闭合则从机器人示范中学习。

## 创新点或方法

EgoCraft 用超过 10 万小时的第一视角视频，结合机器人示范等数据联合预训练 [S20](https://arxiv.org/html/2612.29351v1#S3.SS1.p1.1)。它把人的手腕和机器人的末端运动都换算到当前头部相机坐标系，依据动作转换误差筛选轨迹。人类数据只教手腕运动，手指关节和夹爪开合由对应机器人数据教。训练时，模型联合预测未来视觉特征和动作序列，同时学习回答场景问题。部署时根据观察和指令生成动作，节选未说明是否仍需完整计算未来视觉分支。[S21](https://arxiv.org/html/2612.29351v1#S3.SS2.p4.1) [S22](https://arxiv.org/html/2612.29351v1#S3.SS2.p7.1) [S23](https://arxiv.org/html/2612.29351v1#S4.p1.1) [S24](https://arxiv.org/html/2612.29351v1#S4.F6) [S25](https://arxiv.org/html/2612.29351v1#S4.SS1.p3.1) [S26](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.1)

### 方法如何工作

1. 从第一视角录像提取视频帧和手腕轨迹，结合相机运动计算手腕相对于当前观察视角的运动。
2. 尝试把人手运动转换为机器人动作，根据转换误差判断轨迹是否适合直接模仿。
3. 从画面构造物体定位等问答，并配对当前与未来画面，让缺少可靠动作的视频仍可参与训练。
4. 按样本拥有的有效标签计算训练损失，让动作和未来视觉预测共享信息，同时跳过缺失的关节或夹爪标签。

### 必要术语

- 动作重定向：把人的运动转换成机器人能够表达的运动；本文还利用转换误差筛选动作标签。
- 具身视觉问答：围绕操作场景中的物体和空间关系提问；帮助模型理解指令指向哪里。
- 流匹配：学习怎样把噪声逐渐变成目标数据；本文用它共同生成动作序列和未来画面特征。

## 证据

仿真中，RoboCasa365 和 RoboCasa-GR1-Tabletop 的平均成功率分别为 58.56% 和 87.08% [S11](https://arxiv.org/html/2612.29351v1#S1.p6.1)。真机后训练覆盖 G02 上的 14 项任务，包括少样本、灵巧手和长流程操作，各组匹配训练步数和测试条件 [S34](https://arxiv.org/html/2612.29351v1#S6.p1.1) [S35](https://arxiv.org/html/2612.29351v1#S6.fig1.1) [S36](https://arxiv.org/html/2612.29351v1#S6.p3.1) [S37](https://arxiv.org/html/2612.29351v1#S6.p4.1) [S38](https://arxiv.org/html/2612.29351v1#S6.T3) [S39](https://arxiv.org/html/2612.29351v1#S6.T3.4)。作者提到与 π₀.₅ 比较 [S5](https://arxiv.org/html/2612.29351v1#S0.F1)，但节选未给出对应分数，无法判断领先幅度。一个明确的消融发现是，加入更细的人手表示反而降低了下游灵巧操作表现 [S43](https://arxiv.org/html/2612.29351v1#S8.p3.1)。

## 局限

作者尚未分清细粒度人手监督的负面效果来自姿态估计误差，还是人手与机械手结构差异 [S43](https://arxiv.org/html/2612.29351v1#S8.p3.1)。训练也混入了机器人数据，现有分数不能单独归功于人类视频的规模。

- **判断**：值得精读数据处理和监督消融，尤其是如何决定一段视频可以参与哪些训练任务。

## 研究关联

处理来源混杂的示范时，可以逐项决定哪些标签值得信任。即使看不清手指，只要还能看清物体怎样移动，就可以保留视频来学习动作后果，避免让错误手势影响控制。

### 下一步读哪里

先读 [S21](https://arxiv.org/html/2612.29351v1#S3.SS2.p4.1) [S22](https://arxiv.org/html/2612.29351v1#S3.SS2.p7.1) 的坐标转换和动作通道，再看 [S25](https://arxiv.org/html/2612.29351v1#S4.SS1.p3.1) [S26](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.1) [S27](https://arxiv.org/html/2612.29351v1#S4.E6) [S28](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.2) [S29](https://arxiv.org/html/2612.29351v1#S4.E7) [S30](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.3) [S31](https://arxiv.org/html/2612.29351v1#S4.EGx1) [S32](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.4) 哪些样本参与哪些损失。按 [S40](https://arxiv.org/html/2612.29351v1#S7.p1.1) 核查筛选动作、加入视觉预测和问答各自的收益，并留意真机完整成功率与部分完成分数的区别。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：39
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.29351v1
- 获取时间：2026-12-20T00:12:54.021015+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2612.29351v1#p1.2.1)
- [S2] [正文 · 正文段落 2](https://arxiv.org/html/2612.29351v1#p1.2.2)
- [S3] [正文 · 正文段落 3](https://arxiv.org/html/2612.29351v1#p3.1)
- [S4] [正文 · 正文段落 4](https://arxiv.org/html/2612.29351v1#p4.1)
- [S5] [正文 · 正文段落 5](https://arxiv.org/html/2612.29351v1#S0.F1)
- [S6] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.29351v1#S1.p1.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.29351v1#S1.p2.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.29351v1#S1.p3.1)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.29351v1#S1.p4.1)
- [S10] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.29351v1#S1.p5.1)
- [S11] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.29351v1#S1.p6.1)
- [S12] [1 Introduction · 正文段落 15](https://arxiv.org/html/2612.29351v1#S1.I1.i2)
- [S13] [1 Introduction · 正文段落 16](https://arxiv.org/html/2612.29351v1#S1.I1.i3)
- [S14] [1 Introduction · 正文段落 17](https://arxiv.org/html/2612.29351v1#S1.F2)
- [S15] [2.1 From Human Video to Robot Policies · 正文段落 18](https://arxiv.org/html/2612.29351v1#S2.SS1.p1.1)
- [S16] [2.2 Learning Visual Dynamics and Embodied Grounding · 正文段落 19](https://arxiv.org/html/2612.29351v1#S2.SS2.p1.1)
- [S17] [2.3 Scaling Egocentric Pre-training · 正文段落 20](https://arxiv.org/html/2612.29351v1#S2.SS3.p1.1)
- [S18] [2.3 Scaling Egocentric Pre-training · 正文段落 21](https://arxiv.org/html/2612.29351v1#S2.SS3.p2.1)
- [S19] [3 Automated Data Processing Pipeline · 正文段落 22](https://arxiv.org/html/2612.29351v1#S3.p1.1)
- [S20] [3.1 Data Sources and Upstream Annotations · 正文段落 23](https://arxiv.org/html/2612.29351v1#S3.SS1.p1.1)
- [S21] [3.2 Unified Observation and Action Representation · 正文段落 34](https://arxiv.org/html/2612.29351v1#S3.SS2.p4.1)
- [S22] [3.2 Unified Observation and Action Representation · 正文段落 44](https://arxiv.org/html/2612.29351v1#S3.SS2.p7.1)
- [S23] [4 EgoCraft Model Training · 正文段落 62](https://arxiv.org/html/2612.29351v1#S4.p1.1)
- [S24] [4 EgoCraft Model Training · 正文段落 63](https://arxiv.org/html/2612.29351v1#S4.F6)
- [S25] [4.1 Model Architecture · 正文段落 68](https://arxiv.org/html/2612.29351v1#S4.SS1.p3.1)
- [S26] [4.2 Training Objectives · 正文段落 69](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.1)
- [S27] [4.2 Training Objectives · 正文段落 70](https://arxiv.org/html/2612.29351v1#S4.E6)
- [S28] [4.2 Training Objectives · 正文段落 71](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.2)
- [S29] [4.2 Training Objectives · 正文段落 72](https://arxiv.org/html/2612.29351v1#S4.E7)
- [S30] [4.2 Training Objectives · 正文段落 73](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.3)
- [S31] [4.2 Training Objectives · 正文段落 74](https://arxiv.org/html/2612.29351v1#S4.EGx1)
- [S32] [4.2 Training Objectives · 正文段落 75](https://arxiv.org/html/2612.29351v1#S4.SS2.p1.4)
- [S33] [4.2 Training Objectives · 正文段落 78](https://arxiv.org/html/2612.29351v1#S4.SS2.p2.2)
- [S34] [6 Real-World Post-training Evaluation · 正文段落 101](https://arxiv.org/html/2612.29351v1#S6.p1.1)
- [S35] [6 Real-World Post-training Evaluation · 正文段落 102](https://arxiv.org/html/2612.29351v1#S6.fig1.1)
- [S36] [6 Real-World Post-training Evaluation · 正文段落 103](https://arxiv.org/html/2612.29351v1#S6.p3.1)
- [S37] [6 Real-World Post-training Evaluation · 正文段落 104](https://arxiv.org/html/2612.29351v1#S6.p4.1)
- [S38] [6 Real-World Post-training Evaluation · 正文段落 105](https://arxiv.org/html/2612.29351v1#S6.T3)
- [S39] [6 Real-World Post-training Evaluation · 正文段落 106](https://arxiv.org/html/2612.29351v1#S6.T3.4)
- [S40] [7 Ablations · 正文段落 126](https://arxiv.org/html/2612.29351v1#S7.p1.1)
- [S41] [7 Ablations · 正文段落 127](https://arxiv.org/html/2612.29351v1#S7.F20)
- [S42] [7 Ablations · 正文段落 128](https://arxiv.org/html/2612.29351v1#S7.p2.1)
- [S43] [8 Discussion and Future Work · 正文段落 177](https://arxiv.org/html/2612.29351v1#S8.p3.1)
- [S44] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 201](https://arxiv.org/html/2612.29351v1#A3.p1.1)
- [S45] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 202](https://arxiv.org/html/2612.29351v1#A3.p2.1)
- [S46] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 203](https://arxiv.org/html/2612.29351v1#A3.p3.1)
- [S47] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 204](https://arxiv.org/html/2612.29351v1#A3.p4.1)
- [S48] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 205](https://arxiv.org/html/2612.29351v1#A3.p5.1)
- [S49] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 220](https://arxiv.org/html/2612.29351v1#A3.p20.p1.1)
- [S50] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 221](https://arxiv.org/html/2612.29351v1#A3.p20.p13.1.1)
- [S51] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 222](https://arxiv.org/html/2612.29351v1#A3.p20.p13.2.1)
- [S52] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 223](https://arxiv.org/html/2612.29351v1#A3.p20.p13.3)
- [S53] [Appendix C Scoring Criteria for Real-World Robot Tasks · 正文段落 236](https://arxiv.org/html/2612.29351v1#A3.p21.p1.2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/EgoCraft A Recipe for Turning Human Experience into Robot Skills.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Egocentric human videos capture everyday manipulation at scale, providing diverse interactions and environmental contexts for robot policy learning. However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics. Hence, careful design is required to harness the full potential of egocentric data. In this work, we investigate how to comprehensively incorporate egocentric data to effectively transfer human experience into robot skills. To begin with, we devise an automated data processing pipeline, which transforms raw recordings into a comprehensive training corpus spanning multiple dimensions of supervision: visual sequences capturing environmental dynamics, diverse visual question answering (VQA) pairs supporting semantic understanding and embodied grounding, and reliable action trajectories representing manipulation behaviors. Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos. A unified architecture is designed to enable joint, end-to-end learning of visual dynamics, language grounding, and manipulation from these heterogeneous data sources. Then, we perform extensive simulation and real-world evaluations, covering zero-shot transfer, few-shot adaptation, long-horizon execution, and dexterous manipulation. EgoCraft achieves 58.56% average success rate on RoboCasa365 and 87.08% on RoboCasa GR1 Tabletop, demonstrating the effectiveness of our approach. Moreover, detailed ablation studies are conducted to further evaluate the contributions of visual prediction and embodied grounding, as well as the effects of action supervision quality and representation granularity. These findings provide empirical guidance, from supervision design to training strategy, for effective use of egocentric data.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.29351v1
- Authors: Yan Huang, Linqing Zhong, Yang Zhao, Yingqiao Wang, Xinyue Zhang, Yuan Xu, Ziyu Xiong, Jing Wu, Renxue Wan, Bingcheng Peng, Aogelijiang Niyazi, Daizhen Lv, Lianjin Ye, Zhiwen Hou, Bowen Jiang, Kunyu Yu, Guanghui Ren, Xuan Hu, Zhikai Cai, Geng Xi, Wenbo Ding, Maoqing Yao
- Published: 2026-12-17T18:38:59Z
- Age days: 2

</details>
