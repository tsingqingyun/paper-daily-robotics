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
url: "https://arxiv.org/abs/2612.17024v1"
published: "2026-12-10T16:15:30Z"
age_days: 1
score: 36
created: 2026-12-12
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> DoS-VLA 先让带避障约束的教师在原动作被挡时朝当前阶段目标前进，再让学生模仿教师实际执行的动作。学生训练时更常看到避障修正和阶段切换，部署时直接用视觉、指令和本体状态出动作。

## 问题

桌面操作遇到障碍时，常见安全过滤器会选一个最接近原指令的可行动作。如果原指令指向障碍，最小修改可能让机械臂停住或在障碍边缘徘徊。要继续完成任务，教师需要知道这个阶段该往哪走，以及何时值得偏离原策略。部署端还可能拿不到教师使用的物体几何和接触状态。[S6](https://arxiv.org/html/2612.17024v1#S1.p2.1) [S7](https://arxiv.org/html/2612.17024v1#S1.p3.1) [S8](https://arxiv.org/html/2612.17024v1#S1.p4.1) [S16](https://arxiv.org/html/2612.17024v1#S3.p1.1) [S17](https://arxiv.org/html/2612.17024v1#S3.SS1.p1.1)

### 用一个例子理解

理解用例（非论文实验）｜输入是把积木放上托盘的指令、画面和关节状态，途中有个空盒。教师发现直线路径受限，就在可行范围内选一段仍朝托盘推进的侧向动作。这段真实执行的修正被更频繁地抽到，学生部署时据可见输入输出一个避开盒子的动作块。

## 创新点或方法

教师把冻结 VLA 的参考动作和当前阶段的目标位移一起放进带控制障碍函数约束的二次规划。强化学习只训练一个引导系数，按动作块调整两项目标的相对权重，几何约束保持固定。随后用成功且无碰撞的教师回合训练学生。监督目标取教师实际执行的前缀，用带掩码的条件流匹配学习，并提高大幅修正或发生阶段切换的前缀的抽样概率。学生推理时直接生成动作，教师的特权几何、显式阶段跟踪和在线求解器只在生成监督时用到。[S4](https://arxiv.org/html/2612.17024v1#S0.F1) [S11](https://arxiv.org/html/2612.17024v1#S1.I1.i2) [S16](https://arxiv.org/html/2612.17024v1#S3.p1.1) [S17](https://arxiv.org/html/2612.17024v1#S3.SS1.p1.1) [S18](https://arxiv.org/html/2612.17024v1#S3.SS2.p1.1) [S19](https://arxiv.org/html/2612.17024v1#S3.E6) [S20](https://arxiv.org/html/2612.17024v1#S3.SS2.p4.3) [S21](https://arxiv.org/html/2612.17024v1#S3.SS3.p1.1) [S22](https://arxiv.org/html/2612.17024v1#S3.SS3.p2.1) [S23](https://arxiv.org/html/2612.17024v1#S3.E9) [S24](https://arxiv.org/html/2612.17024v1#S3.SS3.p2.2) [S25](https://arxiv.org/html/2612.17024v1#S3.SS3.p3.1)

### 方法如何工作

1. 把参考动作、阶段目标和障碍几何放入教师求解器，给受阻动作一个可行的推进方向。
2. 用强化学习调整每个动作块的引导强度，让教师随当前阶段在跟随原动作和向目标移动之间调节。
3. 保存成功且无碰撞的回合，将学生可见的输入与教师真正执行的前缀配对，标记明显修正和阶段切换。
4. 提高事件片段的抽样概率并训练学生生成动作。部署时，学生用当前观测直接输出动作块。

### 必要术语

- 控制障碍函数二次规划（CBF-QP）：在建模的安全条件下寻找符合目标的可行动作；这里用于教师执行。
- 策略蒸馏：用教师动作监督学生；这里传递的是经修正的执行前缀。
- 条件流匹配：学习如何在给定观测与指令时把噪声逐步变成动作；这里用于训练学生的动作生成模块。

## 证据

SafeLIBERO 仿真含 16 项操作、两个障碍难度。教师安全成功率为 64.25%。表 1 混合训练、验证和测试初始状态，学生安全成功率 66.94%，任务成功率 81.00%，避碰率 72.94%。AEGIS 避碰率 85.00%、安全成功率 29.50%，SafeDojo 安全成功率 51.44%。安全成功要求完成且无违规。[S9](https://arxiv.org/html/2612.17024v1#S1.p5.1) [S30](https://arxiv.org/html/2612.17024v1#S4.T1) [S31](https://arxiv.org/html/2612.17024v1#S4.T1.8.1) [S32](https://arxiv.org/html/2612.17024v1#S4.T1.9) [S33](https://arxiv.org/html/2612.17024v1#S4.SS1.SSS0.Px3.p1.1) [S38](https://arxiv.org/html/2612.17024v1#A4.p1.1) 均匀采样基线在摘要为 64.50%，引言的测试汇总为 65.94%，两处口径需核对。真机仅有称量舟放置和倒液的定性比较。[S1](https://arxiv.org/html/2612.17024v1#abstract1.1) [S9](https://arxiv.org/html/2612.17024v1#S1.p5.1) [S34](https://arxiv.org/html/2612.17024v1#S4.SS5.p1.1) [S35](https://arxiv.org/html/2612.17024v1#S4.SS5.p2.1)

## 局限

作者把未见场景、感知不确定性和延迟下的真机稳健性留待验证。[S36](https://arxiv.org/html/2612.17024v1#S5.p1.1) 学生直接输出动作，教师求解器的约束不会在部署时逐步检查学生动作。我会核查同一留出集上的采样消融，确认增益能否归因于事件采样。

- **判断**：值得读教师目标和学生采样公式。先弄清任务方向怎样进入约束优化，再用口径一致的留出结果判断蒸馏收益。

## 研究关联

安全过滤器可以同时给出可行范围和任务推进方向。把它当教师时，可以记录实际纠偏动作，增加关键片段的训练曝光，再分别量避碰与完成率，判断学生学到了多少。

### 下一步读哪里

读 [S17](https://arxiv.org/html/2612.17024v1#S3.SS1.p1.1) [S18](https://arxiv.org/html/2612.17024v1#S3.SS2.p1.1) [S19](https://arxiv.org/html/2612.17024v1#S3.E6) [S20](https://arxiv.org/html/2612.17024v1#S3.SS2.p4.3) [S21](https://arxiv.org/html/2612.17024v1#S3.SS3.p1.1) 时核查阶段目标如何生成、求解无可行动作时如何处理。用 [S1](https://arxiv.org/html/2612.17024v1#abstract1.1) [S9](https://arxiv.org/html/2612.17024v1#S1.p5.1) [S30](https://arxiv.org/html/2612.17024v1#S4.T1) [S38](https://arxiv.org/html/2612.17024v1#A4.p1.1) 对齐各数据划分和均匀采样结果，再确认事件采样是否在相同数据与训练预算下比较。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.17024v1
- 获取时间：2026-12-12T00:14:17.604751+00:00
- [S1] [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models · 正文段落 1](https://arxiv.org/html/2612.17024v1#abstract1.1)
- [S2] [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models · 正文段落 2](https://arxiv.org/html/2612.17024v1#p1.p1.1)
- [S3] [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models · 正文段落 3](https://arxiv.org/html/2612.17024v1#p1.p1.2)
- [S4] [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models · 正文段落 4](https://arxiv.org/html/2612.17024v1#S0.F1)
- [S5] [1. Introduction · 正文段落 5](https://arxiv.org/html/2612.17024v1#S1.p1.1)
- [S6] [1. Introduction · 正文段落 6](https://arxiv.org/html/2612.17024v1#S1.p2.1)
- [S7] [1. Introduction · 正文段落 7](https://arxiv.org/html/2612.17024v1#S1.p3.1)
- [S8] [1. Introduction · 正文段落 8](https://arxiv.org/html/2612.17024v1#S1.p4.1)
- [S9] [1. Introduction · 正文段落 9](https://arxiv.org/html/2612.17024v1#S1.p5.1)
- [S10] [1. Introduction · 正文段落 11](https://arxiv.org/html/2612.17024v1#S1.I1.i1)
- [S11] [1. Introduction · 正文段落 12](https://arxiv.org/html/2612.17024v1#S1.I1.i2)
- [S12] [1. Introduction · 正文段落 13](https://arxiv.org/html/2612.17024v1#S1.I1.i3)
- [S13] [Vision-Language-Action Models and Safety. · 正文段落 14](https://arxiv.org/html/2612.17024v1#S2.SS0.SSS0.Px1.p1.1)
- [S14] [Runtime Safety Filtering. · 正文段落 15](https://arxiv.org/html/2612.17024v1#S2.SS0.SSS0.Px2.p1.1)
- [S15] [Policy Distillation and Safety Transfer. · 正文段落 16](https://arxiv.org/html/2612.17024v1#S2.SS0.SSS0.Px3.p1.1)
- [S16] [3. Method · 正文段落 17](https://arxiv.org/html/2612.17024v1#S3.p1.1)
- [S17] [3.1. Task-Guided Safety Teacher · 正文段落 18](https://arxiv.org/html/2612.17024v1#S3.SS1.p1.1)
- [S18] [3.2. Adaptive Guidance Learning · 正文段落 33](https://arxiv.org/html/2612.17024v1#S3.SS2.p1.1)
- [S19] [3.2. Adaptive Guidance Learning · 正文段落 36](https://arxiv.org/html/2612.17024v1#S3.E6)
- [S20] [3.2. Adaptive Guidance Learning · 正文段落 42](https://arxiv.org/html/2612.17024v1#S3.SS2.p4.3)
- [S21] [3.3. Event-Aware Policy Distillation · 正文段落 43](https://arxiv.org/html/2612.17024v1#S3.SS3.p1.1)
- [S22] [3.3. Event-Aware Policy Distillation · 正文段落 44](https://arxiv.org/html/2612.17024v1#S3.SS3.p2.1)
- [S23] [3.3. Event-Aware Policy Distillation · 正文段落 45](https://arxiv.org/html/2612.17024v1#S3.E9)
- [S24] [3.3. Event-Aware Policy Distillation · 正文段落 46](https://arxiv.org/html/2612.17024v1#S3.SS3.p2.2)
- [S25] [3.3. Event-Aware Policy Distillation · 正文段落 47](https://arxiv.org/html/2612.17024v1#S3.SS3.p3.1)
- [S26] [3.3. Event-Aware Policy Distillation · 正文段落 48](https://arxiv.org/html/2612.17024v1#S3.E10)
- [S27] [3.3. Event-Aware Policy Distillation · 正文段落 49](https://arxiv.org/html/2612.17024v1#S3.SS3.p3.2)
- [S28] [3.3. Event-Aware Policy Distillation · 正文段落 53](https://arxiv.org/html/2612.17024v1#alg1)
- [S29] [4. Experiments · 正文段落 54](https://arxiv.org/html/2612.17024v1#S4.p1.1)
- [S30] [4. Experiments · 正文段落 55](https://arxiv.org/html/2612.17024v1#S4.T1)
- [S31] [4. Experiments · 正文段落 56](https://arxiv.org/html/2612.17024v1#S4.T1.8.1)
- [S32] [4. Experiments · 正文段落 57](https://arxiv.org/html/2612.17024v1#S4.T1.9)
- [S33] [Evaluation metrics. · 正文段落 61](https://arxiv.org/html/2612.17024v1#S4.SS1.SSS0.Px3.p1.1)
- [S34] [4.5. Qualitative Real-World Evaluation · 正文段落 76](https://arxiv.org/html/2612.17024v1#S4.SS5.p1.1)
- [S35] [4.5. Qualitative Real-World Evaluation · 正文段落 77](https://arxiv.org/html/2612.17024v1#S4.SS5.p2.1)
- [S36] [5. Conclusion · 正文段落 78](https://arxiv.org/html/2612.17024v1#S5.p1.1)
- [S37] [Policy inputs and output. · 正文段落 89](https://arxiv.org/html/2612.17024v1#A2.T4)
- [S38] [Appendix D Per-Task Results · 正文段落 99](https://arxiv.org/html/2612.17024v1#A4.p1.1)
- [S39] [Appendix D Per-Task Results · 正文段落 100](https://arxiv.org/html/2612.17024v1#A4.p2.1)
- [S40] [Appendix E Real-World Experiments · 正文段落 106](https://arxiv.org/html/2612.17024v1#A5.p1.1)
- [S41] [Appendix E Real-World Experiments · 正文段落 107](https://arxiv.org/html/2612.17024v1#A5.F7)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/DoS-VLA Distilling Optimized Safety Policies into Vision-Language-Action Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging. Existing runtime safety filters typically enforce geometric constraints by minimizing deviations from nominal actions, yet lack explicit guidance for advancing the task when those actions are obstructed. To address this limitation, we propose DoS-VLA, a two-stage framework comprising task-guided safety teacher construction and event-aware policy distillation. In the first stage, the teacher incorporates stage-dependent geometric goals into a control barrier function-based quadratic program to promote task progress under safety constraints. A reinforcement learning policy adaptively adjusts the guidance strength to balance adherence to nominal actions with progress toward these goals. In the second stage, event-aware flow matching distills the teacher's executed actions from successful, collision-free trajectories into a VLA student. The resulting student generates actions directly from observations and language instructions, without requiring privileged geometric information or online safety optimization. On SafeLIBERO, the adaptive teacher achieves a $64.25\%$ safe success rate (SSR) across 32 task--level configurations. Event-aware sampling achieves $66.94\%$ student SSR, compared with $64.50\%$ for uniform sampling, while attaining an $81.00\%$ task success rate.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17024v1
- Authors: Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin, Jiabin Lou, Jie Luo, Zhaoxin Fan, Wenjun Wu
- Published: 2026-12-10T16:15:30Z
- Age days: 1

</details>
