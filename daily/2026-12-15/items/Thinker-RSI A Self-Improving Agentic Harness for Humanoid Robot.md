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
url: "https://arxiv.org/abs/2612.18668v1"
published: "2026-12-11T15:17:25Z"
age_days: 3
score: 39
created: 2026-12-15
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Thinker-RSI 让人形机器人在执行前预览候选动作的后果，执行后检查实际结果，并把经验分别用来改进决策规则和训练动作模型。它最巧的地方是，失败记录也能成为有用的训练数据。

## 问题

人形机器人走到桌前，还得停在手能够够到目标、身体能够保持稳定的位置。擅长生成全身动作的模型未必能精确控制手腕，擅长抓取的策略又未必知道该怎样调整站姿。长任务中反复调用大模型、保留全部历史也很昂贵。[S5](https://arxiv.org/html/2612.18668v1#S1.p1.1) [S6](https://arxiv.org/html/2612.18668v1#S1.F1) [S7](https://arxiv.org/html/2612.18668v1#S1.p2.1) [S8](https://arxiv.org/html/2612.18668v1#S1.p3.1)[S14](https://arxiv.org/html/2612.18668v1#S2.SS3.p2.1)

### 用一个例子理解

理解用例（非论文实验）：输入“走到矮柜前，把文件盒放进下层”。机器人生成几种下蹲姿势，选择手能伸进柜格的一种。首次放置后盒子滑出，系统调整位置重试，把成功片段用于训练动作策略，并让预测模型学习两次放置的不同后果。

## 创新点或方法

Thinker-RSI 把工作分给高层推理系统 S2、技能库 S1 和实时控制器 S0。执行时，S2 根据子目标调用技能，通过预测视频检查候选动作可能造成的结果，再由 S0 执行并返回实测反馈。跨回合改进时，Harness RSI 把经验整理成以后可以检索的检查条件和补救办法。Policy RSI 则把验证成功的片段交给动作策略学习，把成功和失败的动作及后续画面都交给世界动作模型学习。这样可以分别改进该如何决策和动作本身的可靠性。[S8](https://arxiv.org/html/2612.18668v1#S1.p3.1)[S15](https://arxiv.org/html/2612.18668v1#S3.SS1.p2.1) [S16](https://arxiv.org/html/2612.18668v1#S3.SS2.SSS0.Px1.p1.1) [S17](https://arxiv.org/html/2612.18668v1#S3.SS3.p1.1) [S18](https://arxiv.org/html/2612.18668v1#S3.F3) [S19](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.p1.1) [S20](https://arxiv.org/html/2612.18668v1#S3.F5) [S21](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.Px1.p1.2) [S22](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.Px1.p1.3)

### 方法如何工作

1. 根据当前子目标检索相关历史画面、成功条件和恢复经验，减少高层模型反复阅读完整记录的负担。
2. 调用操作或全身运动技能生成候选动作，结合场景几何检查下一步是否能够够到目标。
3. 对操作候选预测执行后的画面，高层系统据此选择动作和执行时长，再交给实时控制器。
4. 读取实测结果判断任务进度，失败时从当前状态尝试恢复，把有效检查和补救办法写入记忆。
5. 将验证成功的动作片段用于训练策略，将时间对齐的动作和实测画面用于训练预测模型，供后续任务使用。

### 必要术语

- 技能编排：根据当前目标决定调用哪个技能、执行多久以及何时重试；由高层推理系统负责。
- HMR：从历史执行中检索有关的画面、检查条件和恢复经验；让机器人复用过去的处理办法。
- A2V：输入候选动作并预测接下来的场景画面；帮助高层系统在实际执行前比较方案。
- 逆运动学：根据手腕等部位的目标位置反求关节姿态；用于修正生成的全身动作，使手更接近操作目标。

## 证据

Walker C1 的 MuJoCo 下蹲实验覆盖六种目标条件，每种有五组配对初始扰动。加入手臂逆运动学修正后，手腕执行位置误差从36.33厘米降到3.41厘米，但直接用全身逆运动学可达2.11厘米。修正方案的骨盆下降误差则更低，为1.84厘米，对照为7.71厘米。[S31](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p1.1) [S32](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p2.1) [S33](https://arxiv.org/html/2612.18668v1#S4.T6) [S34](https://arxiv.org/html/2612.18668v1#S4.T6.2) [S35](https://arxiv.org/html/2612.18668v1#S4.T6.3) [S36](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p3.1) 作者还测试了 RoboDojo、RoboColiseum、DexJoCo 和真机任务，但节选没有给出双循环逐轮改进的成功率，现有数字主要支持动作修正的作用。

## 局限

作者明确指出，计划手腕误差只有0.01厘米时，实际执行仍有3.41厘米误差，保持姿势时漂移较小也不能证明接触稳定。[S36](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p3.1) [S37](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p4.1) 真机开发测试与 SIMPLE 仿真基线协议不同，不能直接排名。[S39](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS2.p3.1) 我还会核查多轮更新后旧技能是否退化。

- **判断**：值得读经验如何筛选和复用，以及全身动作评测部分。要判断递归自改进是否长期有效，还需查看分轮实验和两个循环各自的贡献。

## 研究关联

失败轨迹该怎么用，取决于训练目标。一次抓空不适合直接教策略模仿，却能教预测模型理解这种抓法会产生什么后果，也能提醒高层决策在抬手前确认是否抓牢。按学习目标分流执行记录，可以保留更多有用信息。

### 下一步读哪里

从 [S16](https://arxiv.org/html/2612.18668v1#S3.SS2.SSS0.Px1.p1.1)[S19](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.p1.1) [S20](https://arxiv.org/html/2612.18668v1#S3.F5) [S21](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.Px1.p1.2) [S22](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.Px1.p1.3) 查看经验条目的适用条件和成功片段怎样验证，再读 [S26](https://arxiv.org/html/2612.18668v1#S3.SS4.SSS3.Px1.p3.1) [S27](https://arxiv.org/html/2612.18668v1#S3.SS4.SSS3.Px2.p1.1) 看场景约束如何修正动作。对照 [S34](https://arxiv.org/html/2612.18668v1#S4.T6.2) [S35](https://arxiv.org/html/2612.18668v1#S4.T6.3) [S36](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p3.1) [S37](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p4.1) 区分计划误差和执行误差，并核查逐轮更新时是否保持相同任务难度和推理预算。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：39
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.18668v1
- 获取时间：2026-12-15T00:13:42.229277+00:00
- [S1] [正文 · 正文段落 1](https://arxiv.org/html/2612.18668v1#p1.2)
- [S2] [正文 · 正文段落 2](https://arxiv.org/html/2612.18668v1#abstract1.1)
- [S3] [正文 · 正文段落 3](https://arxiv.org/html/2612.18668v1#abstract1.2)
- [S4] [正文 · 正文段落 4](https://arxiv.org/html/2612.18668v1#abstract1.3)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.18668v1#S1.p1.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.18668v1#S1.F1)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.18668v1#S1.p2.1)
- [S8] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.18668v1#S1.p3.1)
- [S9] [1 Introduction · 正文段落 13](https://arxiv.org/html/2612.18668v1#S1.I1.i4)
- [S10] [2.1 Robot-Use Agents and Recursive Self-Improvement · 正文段落 14](https://arxiv.org/html/2612.18668v1#S2.SS1.p1.1)
- [S11] [2.2 Vision-Language-Action and World Action Models · 正文段落 15](https://arxiv.org/html/2612.18668v1#S2.SS2.p1.1)
- [S12] [2.2 Vision-Language-Action and World Action Models · 正文段落 16](https://arxiv.org/html/2612.18668v1#S2.SS2.p2.1)
- [S13] [2.3 Whole-Body Locomotion and Loco-manipulation · 正文段落 17](https://arxiv.org/html/2612.18668v1#S2.SS3.p1.1)
- [S14] [2.3 Whole-Body Locomotion and Loco-manipulation · 正文段落 18](https://arxiv.org/html/2612.18668v1#S2.SS3.p2.1)
- [S15] [3.1 Overview of the Harness Architecture · 正文段落 20](https://arxiv.org/html/2612.18668v1#S3.SS1.p2.1)
- [S16] [3.2 Harness RSI via Historical Memory Reuse · 正文段落 23](https://arxiv.org/html/2612.18668v1#S3.SS2.SSS0.Px1.p1.1)
- [S17] [3.3 Manipulation and Policy RSI · 正文段落 25](https://arxiv.org/html/2612.18668v1#S3.SS3.p1.1)
- [S18] [3.3 Manipulation and Policy RSI · 正文段落 26](https://arxiv.org/html/2612.18668v1#S3.F3)
- [S19] [3.3.2 Learning from Execution Feedback · 正文段落 34](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.p1.1)
- [S20] [3.3.2 Learning from Execution Feedback · 正文段落 35](https://arxiv.org/html/2612.18668v1#S3.F5)
- [S21] [3.3.2 Learning from Execution Feedback · 正文段落 36](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.Px1.p1.2)
- [S22] [3.3.2 Learning from Execution Feedback · 正文段落 38](https://arxiv.org/html/2612.18668v1#S3.SS3.SSS2.Px1.p1.3)
- [S23] [3.4.3 Constrained Motion Generation and Selection · 正文段落 54](https://arxiv.org/html/2612.18668v1#S3.SS4.SSS3.Px1.p1.1)
- [S24] [3.4.3 Constrained Motion Generation and Selection · 正文段落 55](https://arxiv.org/html/2612.18668v1#S3.SS4.SSS3.Px1.p2.1)
- [S25] [3.4.3 Constrained Motion Generation and Selection · 正文段落 56](https://arxiv.org/html/2612.18668v1#S3.F8)
- [S26] [3.4.3 Constrained Motion Generation and Selection · 正文段落 57](https://arxiv.org/html/2612.18668v1#S3.SS4.SSS3.Px1.p3.1)
- [S27] [3.4.3 Constrained Motion Generation and Selection · 正文段落 58](https://arxiv.org/html/2612.18668v1#S3.SS4.SSS3.Px2.p1.1)
- [S28] [4.1 Experimental Setup · 正文段落 73](https://arxiv.org/html/2612.18668v1#S4.SS1.p1.1)
- [S29] [4.2 Manipulation Experiments · 正文段落 74](https://arxiv.org/html/2612.18668v1#S4.SS2.p1.1)
- [S30] [4.3 Whole-Body Loco-Manipulation Experiments · 正文段落 99](https://arxiv.org/html/2612.18668v1#S4.SS3.p1.1)
- [S31] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 100](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p1.1)
- [S32] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 101](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p2.1)
- [S33] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 102](https://arxiv.org/html/2612.18668v1#S4.T6)
- [S34] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 103](https://arxiv.org/html/2612.18668v1#S4.T6.2)
- [S35] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 104](https://arxiv.org/html/2612.18668v1#S4.T6.3)
- [S36] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 105](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p3.1)
- [S37] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 106](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS1.p4.1)
- [S38] [4.3.1 Motion-Level Evaluation in Simulation · 正文段落 107](https://arxiv.org/html/2612.18668v1#S4.F13)
- [S39] [4.3.2 Task-Level Evaluation on Walker C1 · 正文段落 110](https://arxiv.org/html/2612.18668v1#S4.SS3.SSS2.p3.1)
- [S40] [5 Conclusion and Future Work · 正文段落 137](https://arxiv.org/html/2612.18668v1#S5.p2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Thinker-RSI A Self-Improving Agentic Harness for Humanoid Robot.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18668v1
- Authors: Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo, Baiyu Pan, Xiao Ren, Jiyuan Wang, Yiming Wang, Xiongwei Zhao, Yu Zheng
- Published: 2026-12-11T15:17:25Z
- Age days: 3

</details>
