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
url: "https://arxiv.org/abs/2612.19032v1"
published: "2026-12-11T18:59:17Z"
age_days: 3
score: 39
created: 2026-12-15
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习"]
---

# Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> VTA 先让视频模型想象机器人应该怎样完成一段操作，再把视频压缩成控制器可以反复读取的计划记忆。机器人每次纠偏只需结合记忆和实时画面，无须重新生成整段视频。

## 问题

视频模型可以想象用哪只手抓、如何绕过障碍、最后怎样放置物体。但物体位置稍有偏差，预先生成的动作就可能失效。机器人需要频繁根据新观测修正动作，而完整的视频生成既昂贵，也没必要跟随每一次控制更新。[S4](https://arxiv.org/html/2612.19032v1#S1.p2.1) [S5](https://arxiv.org/html/2612.19032v1#S1.p3.1) [S6](https://arxiv.org/html/2612.19032v1#S1.p4.1)

### 用一个例子理解

理解用例（非论文实验）：输入“从花瓶左侧绕过去，把橙子放进盘里”和桌面图像。视频模型生成完整绕行和放置过程，逆动力学模型提取计划记忆。执行时橙子轻微滚动，控制器根据新画面调整夹爪位置，同时沿原定方向绕过花瓶。

## 创新点或方法

VTA 按有完整含义的子任务生成视频，让接近、抓取、搬运和放置能够一起规划。训练分两阶段，先用机器人示范微调视频模型，再冻结它，联合训练逆动力学模型和 VLA 控制器。逆动力学模型从视觉变化还原动作，控制器的预测误差也会反向更新它，促使中间记忆保留纠偏需要的信息。推理时，控制器结合计划记忆和最新观测反复输出短动作段，当前执行步数用完后再调用规划器。[S15](https://arxiv.org/html/2612.19032v1#S3.SS1.SSS0.Px5.p1.1)[S18](https://arxiv.org/html/2612.19032v1#S3.SS6.p1.1) [S19](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px1.p1.1) [S20](https://arxiv.org/html/2612.19032v1#S3.E7) [S21](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px1.p1.2) [S22](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p1.1) [S23](https://arxiv.org/html/2612.19032v1#S3.E8) [S24](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p1.2) [S25](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p2.1) [S26](https://arxiv.org/html/2612.19032v1#S3.E9)

### 方法如何工作

1. 规划器根据指令和当前场景确定一个完整子任务，保留抓取方式、路径和放置方向之间的联系。
2. 视频模型一次生成该子任务的视觉过程，让前后动作阶段能够相互协调。
3. 逆动力学模型把视频压缩成与机器人动作有关的记忆，减少后续反复处理视频的开销。
4. 控制器读取记忆和实时观测，连续预测短动作段，根据实际偏差调整执行。
5. 当前计划的执行步数用完后，规划器根据更新后的场景决定下一段操作。

### 必要术语

- 视觉思维：模型生成的完整操作视频表示；同时描述目标和达到目标的动作过程。
- 逆动力学模型：从观察到的运动反推动作；本文还用它提取供控制器读取的计划记忆。
- 计划记忆：由视频提取的紧凑中间特征；让控制器多次纠偏时能够复用原计划。
- 闭环控制：执行过程中根据最新观测调整动作；用于处理想象画面与真实执行之间的偏差。

## 证据

RoboDojo-Open 仿真中，约20小时适配后，生成视频的指令遵循率为88.13%，实际任务平均成功率为31.50%，去掉强化学习为7.00%。[S32](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px3.p1.1) [S33](https://arxiv.org/html/2612.19032v1#S5.T1) [S34](https://arxiv.org/html/2612.19032v1#S5.T1.4.1) RoboTwin 随机场景成功率为83.80%，对照 PatchWAM 为66.72%。[S36](https://arxiv.org/html/2612.19032v1#S5.T2.4) AgileX NERO 真机五个未见任务上，VTA 成功率81%，Astra 直接控制为84%，平均完成时间从约15分钟缩短到25秒。两者每项分别测试20次和5次。[S7](https://arxiv.org/html/2612.19032v1#S1.p5.1)[S31](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px2.p1.1)

## 局限

作者给出了直接反例，倾倒任务的视频指令遵循率为100%，经过强化学习后执行成功率仍为0%。[S34](https://arxiv.org/html/2612.19032v1#S5.T1.4.1)[S38](https://arxiv.org/html/2612.19032v1#S6.SS0.SSS0.Px4.p1.1) 真机对照的试验次数也不对等，81%与84%只能说明这批测试结果接近，尚不足以证明两者等效。

- **判断**：值得精读联合训练和失败案例，尤其是为什么控制误差必须反向塑造计划记忆，这比单看视频生成效果更能解释方法。

## 研究关联

可以把规划质量和执行能力分别测量。若生成视频已经正确展示抓取方式，真机却持续失败，接下来值得优先补充接触操作示范、反馈训练或控制精度测试。继续增加视频生成能力未必能解决这个瓶颈。

### 下一步读哪里

先读 [S24](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p1.2) [S25](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p2.1) [S26](https://arxiv.org/html/2612.19032v1#S3.E9) 的两个训练目标，再对照 [S33](https://arxiv.org/html/2612.19032v1#S5.T1) [S34](https://arxiv.org/html/2612.19032v1#S5.T1.4.1) 逐任务比较视频正确率与执行成功率。随后核查 [S15](https://arxiv.org/html/2612.19032v1#S3.SS1.SSS0.Px5.p1.1) 的重规划时机，以及计划明显失效时能否提前触发更新。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：39
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.19032v1
- 获取时间：2026-12-15T00:13:41.090106+00:00
- [S1] [Visual Thought Action Model Grounding Video Foundation Models for Generalizable Robot Manipulation · 正文段落 1](https://arxiv.org/html/2612.19032v1#abstract1.1)
- [S2] [Visual Thought Action Model Grounding Video Foundation Models for Generalizable Robot Manipulation · 正文段落 2](https://arxiv.org/html/2612.19032v1#S0.F1)
- [S3] [I Introduction · 正文段落 3](https://arxiv.org/html/2612.19032v1#S1.p1.1)
- [S4] [I Introduction · 正文段落 4](https://arxiv.org/html/2612.19032v1#S1.p2.1)
- [S5] [I Introduction · 正文段落 5](https://arxiv.org/html/2612.19032v1#S1.p3.1)
- [S6] [I Introduction · 正文段落 6](https://arxiv.org/html/2612.19032v1#S1.p4.1)
- [S7] [I Introduction · 正文段落 7](https://arxiv.org/html/2612.19032v1#S1.p5.1)
- [S8] [I Introduction · 正文段落 8](https://arxiv.org/html/2612.19032v1#S1.p6.1)
- [S9] [I Introduction · 正文段落 11](https://arxiv.org/html/2612.19032v1#S1.I1.i1)
- [S10] [I Introduction · 正文段落 12](https://arxiv.org/html/2612.19032v1#S1.I1.i2)
- [S11] [I Introduction · 正文段落 13](https://arxiv.org/html/2612.19032v1#S1.I1.i3)
- [S12] [II Related Work · 正文段落 14](https://arxiv.org/html/2612.19032v1#S2.SS0.SSS0.Px1.p1.1)
- [S13] [II Related Work · 正文段落 15](https://arxiv.org/html/2612.19032v1#S2.SS0.SSS0.Px1.p2.1)
- [S14] [II Related Work · 正文段落 19](https://arxiv.org/html/2612.19032v1#S2.SS0.SSS0.Px3.p1.1)
- [S15] [III-A Problem Formulation and Agentic Execution Interface · 正文段落 43](https://arxiv.org/html/2612.19032v1#S3.SS1.SSS0.Px5.p1.1)
- [S16] [III-C Inherited Multimodal In-Context Learning · 正文段落 48](https://arxiv.org/html/2612.19032v1#S3.SS3.p1.1)
- [S17] [III-C Inherited Multimodal In-Context Learning · 正文段落 51](https://arxiv.org/html/2612.19032v1#S3.SS3.p2.1)
- [S18] [III-F Two-Stage Training · 正文段落 62](https://arxiv.org/html/2612.19032v1#S3.SS6.p1.1)
- [S19] [III-F Two-Stage Training · 正文段落 63](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px1.p1.1)
- [S20] [III-F Two-Stage Training · 正文段落 64](https://arxiv.org/html/2612.19032v1#S3.E7)
- [S21] [III-F Two-Stage Training · 正文段落 65](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px1.p1.2)
- [S22] [III-F Two-Stage Training · 正文段落 66](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p1.1)
- [S23] [III-F Two-Stage Training · 正文段落 67](https://arxiv.org/html/2612.19032v1#S3.E8)
- [S24] [III-F Two-Stage Training · 正文段落 68](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p1.2)
- [S25] [III-F Two-Stage Training · 正文段落 69](https://arxiv.org/html/2612.19032v1#S3.SS6.SSS0.Px2.p2.1)
- [S26] [III-F Two-Stage Training · 正文段落 70](https://arxiv.org/html/2612.19032v1#S3.E9)
- [S27] [IV-A Reinforcement Learning with Dense Video Reward · 正文段落 75](https://arxiv.org/html/2612.19032v1#S4.SS1.p2.1)
- [S28] [V Experimental Evaluation · 正文段落 96](https://arxiv.org/html/2612.19032v1#S5.p1.1)
- [S29] [V Experimental Evaluation · 正文段落 97](https://arxiv.org/html/2612.19032v1#S5.F7)
- [S30] [V-A Evaluation Setup · 正文段落 98](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px1.p1.1)
- [S31] [V-A Evaluation Setup · 正文段落 99](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px2.p1.1)
- [S32] [V-A Evaluation Setup · 正文段落 100](https://arxiv.org/html/2612.19032v1#S5.SS1.SSS0.Px3.p1.1)
- [S33] [V-A Evaluation Setup · 正文段落 101](https://arxiv.org/html/2612.19032v1#S5.T1)
- [S34] [V-A Evaluation Setup · 正文段落 102](https://arxiv.org/html/2612.19032v1#S5.T1.4.1)
- [S35] [V-A Evaluation Setup · 正文段落 103](https://arxiv.org/html/2612.19032v1#S5.T2)
- [S36] [V-A Evaluation Setup · 正文段落 104](https://arxiv.org/html/2612.19032v1#S5.T2.4)
- [S37] [V-D Real-World Benchmark · 正文段落 114](https://arxiv.org/html/2612.19032v1#S5.SS4.p1.1)
- [S38] [VI Discussion and Limitations · 正文段落 156](https://arxiv.org/html/2612.19032v1#S6.SS0.SSS0.Px4.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Visual Thought Action Model Grounding Video Foundation Models for Generalizable.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Powerful general-purpose video foundation models offer a promising source of transferable manipulation knowledge beyond costly robot demonstrations. Yet visual instruction following does not directly translate into effective closed-loop robot control. We introduce Visual Thought Action (VTA), an agentic framework that grounds pretrained video priors in robot manipulation through visual thought, a dense spatiotemporal representation capturing both what to accomplish and how to accomplish it. VTA organizes manipulation into agent-defined semantic subtasks, each imagined as a coherent visual event, preserving the native joint generation paradigm of pretrained video models. An inverse dynamics model compiles each visual plan into compact, action-grounded memory, which a vision-language-action expert reuses for high-frequency feedback control. This design decouples the semantic horizon of visual planning from the frequency of physical execution. With only approximately 20 hours of target-embodiment adaptation data, the MiniMax H3 video expert achieves 88.13% visual instruction following on RoboDojo-Open. VTA achieves 83.8% success on RoboTwin Clean2Random and 81% across five unseen real-world tasks without task-specific fine-tuning. Compared with GPT-6 Astra direct control, VTA achieves comparable success (81% vs. 84%) with an approximately 36x speedup, reducing average task completion time from approximately 15 minutes to 25 seconds. Beyond execution, visual thought serves as a reusable interface for multimodal in-context learning, dense reward guidance, and synthetic demonstration generation. These results suggest that broad manipulation knowledge can be acquired through large-scale video pretraining and grounded in efficient robot control with limited embodiment-specific data.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.19032v1
- Authors: Juncheng Mu, Chengyu Bai, Longfei Li, Chenxiao Zhang, Youliang Zhang, Shaoting Qiao, Heyuan Yao, Hao Luo, Zhilong Zhang, Guanghao Li, Shanghang Zhang, Boyi Li, Huazhe Xu, Qian Wang
- Published: 2026-12-11T18:59:17Z
- Age days: 3

</details>
