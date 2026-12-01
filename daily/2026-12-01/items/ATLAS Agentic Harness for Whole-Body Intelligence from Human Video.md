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
url: "https://arxiv.org/abs/2611.39194v1"
published: "2026-11-29T00:55:22Z"
age_days: 2
score: 44
created: 2026-12-01
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> ATLAS 让人形机器人用一段相关的人类视频和一句指令学习新任务：保留示范里的全身配合，把走路路线和手的接触位置按现场重排。执行时，手伸偏了就学着补偿，找错目标或误判成功则交给智能体复查。

## 问题

人会走到物体旁、蹲下并伸手，但把这段动作搬到机器人身上有两道坎。示范里的抓取点未必对应现场物体，目标找对了，机器人的手也可能因身体差异或跟踪偏差够不到。直接训练视觉语言动作模型或世界动作模型需要大量数据和算力，预写技能也要求新任务能用现成动作拼出来。[S6](https://arxiv.org/html/2611.39194v1#S1.p1.1)[S7](https://arxiv.org/html/2611.39194v1#S1.p2.1)[S13](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px3.p1.1)

### 用一个例子理解

理解用例（非论文实验）：输入是一段人弯腰捡软包的视频和“捡起地上的海绵”。机器人找到海绵，把示范的伸手终点移到海绵上。若第一次伸手偏短，日志会用于训练后续尝试的命令补偿。闭手抬起后，系统检查海绵是否随手离地，没通过就原地再试。

## 创新点或方法

ATLAS 保留预训练智能体和全身跟踪器的权重。智能体先把示范拆成导航和交互，写下找什么、怎么接触、怎么算成功。每次尝试时，系统用感知到的几何重定接触目标，再让跟踪器执行。部署中的训练发生在快环：用机器人日志拟合手对命令的实际响应，再在模型里练一个补偿策略。执行时它在伸手阶段逐步加上有界修正。慢环在控制循环外回看图像，改写目标描述或成功判据，回放验证通过后才应用。[S8](https://arxiv.org/html/2611.39194v1#S1.p3.1)[S15](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px5.p1.1)[S19](https://arxiv.org/html/2611.39194v1#S3.F4)–[S25](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px2.p1.1)

### 方法如何工作

1. 从视频恢复并转到机器人身体上的动作，得到可供编辑的全身参考。[S7](https://arxiv.org/html/2611.39194v1#S1.p2.1)
2. 智能体按指令写出步骤、接触方式和可见成功条件，为现场感知指定要找的目标。[S8](https://arxiv.org/html/2611.39194v1#S1.p3.1)[S18](https://arxiv.org/html/2611.39194v1#S3.SS2.SSS0.Px2.p1.1)
3. 感知模块定位物体，系统规划靠近路线并对齐伸手终点，交给冻结的跟踪器执行。[S17](https://arxiv.org/html/2611.39194v1#S3.SS1.p1.1)
4. 快环把尝试日志变成手部响应模型，并用预测的抓前停留误差训练补偿。下次伸手时逐步应用修正。[S19](https://arxiv.org/html/2611.39194v1#S3.F4)–[S23](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px5.p1.1)
5. 若回看发现目标漏检或空抓被算作成功，慢环先用留出的画面检验改写，再将通过的改动用于下一次尝试。[S24](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px1.p1.1)[S25](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px2.p1.1)

### 必要术语

- 全身参考动作：一段描述机器人各部位该怎么动的目标轨迹；ATLAS 编辑这段轨迹后交给跟踪器。
- 接触可供性：物体上适合某种交互的部位或方式；本文用它决定手对到哪里、怎么闭合。
- 基于模型的强化学习：先学命令会造成什么运动，再用预测结果训练控制策略；本文用它减少抓取前的手部误差。

## 证据

SIMPLE 仿真的 XMovePick、XMoveBendPick、BendPick 分别成功 29/30、28/30、30/30，距各任务最佳所列基线至多差一次。基线每任务用 100 条机器人示范微调。作者指出箱子容许厘米级偏差，这组成绩主要体现动作重排的效果。[S27](https://arxiv.org/html/2611.39194v1#S3.T1.3)[S28](https://arxiv.org/html/2611.39194v1#S3.T1)[S31](https://arxiv.org/html/2611.39194v1#S4.SS2.SSS0.Px2.p1.1) 真机捡三种地面物体时，带在线修正的成功率为 63%，无修正为 25%（摘要，[S10](https://arxiv.org/html/2611.39194v1#S1.p5.1)）。楼梯取物和白板写字也有真机演示。[S5](https://arxiv.org/html/2611.39194v1#S0.F1)[S26](https://arxiv.org/html/2611.39194v1#S3.F5)

## 局限

作者把录下来的身体运动当成固定背景来训练补偿，明确说这是小幅修正下的近似。[S20](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px3.p1.1) 我会核查需要大幅改变姿态或一时无法安全重试的任务，是否还能沿用这套更新。真机用机载传感，但视觉语言推理和学习更新由外部电脑承担。[S30](https://arxiv.org/html/2611.39194v1#S4.SS1.SSS0.Px1.p1.1)

- **判断**：值得细读快环如何从尝试日志学到手部补偿，再对照真机捡拾实验看补偿在什么误差范围内奏效。

## 研究关联

手抓空时，可以分别检查目标接触点是否选对，以及手是否到了那个点。只要已有跟踪器大体能复现示范里的身体配合，就值得先测试对齐后的参考动作，再决定是否需要学习手部补偿。

### 下一步读哪里

对照 [S20](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px3.p1.1)–[S23](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px5.p1.1) 核查补偿限幅、命令延迟和策略有效性检查。再看 [S24](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px1.p1.1)[S25](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px2.p1.1)[S40](https://arxiv.org/html/2611.39194v1#A4.p1.1) 中哪些慢环结果来自真机录像回放，哪些来自在线仿真。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：44
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2611.39194v1
- 获取时间：2026-12-01T05:14:40.277180+00:00
- [S1] [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video · 正文段落 1](https://arxiv.org/html/2611.39194v1#abstract1.1)
- [S2] [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video · 正文段落 2](https://arxiv.org/html/2611.39194v1#p1.1)
- [S3] [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video · 正文段落 3](https://arxiv.org/html/2611.39194v1#p2.1)
- [S4] [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video · 正文段落 4](https://arxiv.org/html/2611.39194v1#p3.1)
- [S5] [ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video · 正文段落 6](https://arxiv.org/html/2611.39194v1#S0.F1)
- [S6] [1 Introduction · 正文段落 7](https://arxiv.org/html/2611.39194v1#S1.p1.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2611.39194v1#S1.p2.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2611.39194v1#S1.p3.1)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2611.39194v1#S1.F2)
- [S10] [1 Introduction · 正文段落 12](https://arxiv.org/html/2611.39194v1#S1.p5.1)
- [S11] [VLA and WAM for humanoid whole-body intelligence · 正文段落 13](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px1.p1.1)
- [S12] [Whole-body controllers · 正文段落 14](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px2.p1.1)
- [S13] [Agents and harnesses for humanoids · 正文段落 15](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px3.p1.1)
- [S14] [From human video to humanoid motion · 正文段落 16](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px4.p1.1)
- [S15] [On-device learning · 正文段落 17](https://arxiv.org/html/2611.39194v1#S2.SS0.SSS0.Px5.p1.1)
- [S16] [On-device learning · 正文段落 18](https://arxiv.org/html/2611.39194v1#S2.F3)
- [S17] [3.1 Task setup and deployment loop · 正文段落 19](https://arxiv.org/html/2611.39194v1#S3.SS1.p1.1)
- [S18] [Task specification · 正文段落 21](https://arxiv.org/html/2611.39194v1#S3.SS2.SSS0.Px2.p1.1)
- [S19] [3.4 Fast system: command correction via online model-based RL · 正文段落 31](https://arxiv.org/html/2611.39194v1#S3.F4)
- [S20] [Training the actor · 正文段落 38](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px3.p1.1)
- [S21] [Training the actor · 正文段落 39](https://arxiv.org/html/2611.39194v1#S3.E4)
- [S22] [Training the actor · 正文段落 40](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px3.p1.2)
- [S23] [Online execution and updates · 正文段落 42](https://arxiv.org/html/2611.39194v1#S3.SS4.SSS0.Px5.p1.1)
- [S24] [Proposing revisions · 正文段落 44](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px1.p1.1)
- [S25] [Validating and applying revisions · 正文段落 45](https://arxiv.org/html/2611.39194v1#S3.SS5.SSS0.Px2.p1.1)
- [S26] [Validating and applying revisions · 正文段落 46](https://arxiv.org/html/2611.39194v1#S3.F5)
- [S27] [Validating and applying revisions · 正文段落 47](https://arxiv.org/html/2611.39194v1#S3.T1.3)
- [S28] [Validating and applying revisions · 正文段落 48](https://arxiv.org/html/2611.39194v1#S3.T1)
- [S29] [4 Experiments and Results · 正文段落 50](https://arxiv.org/html/2611.39194v1#S4.p1.1)
- [S30] [Robot and simulation · 正文段落 51](https://arxiv.org/html/2611.39194v1#S4.SS1.SSS0.Px1.p1.1)
- [S31] [One reference supports competitive performance across three tasks · 正文段落 53](https://arxiv.org/html/2611.39194v1#S4.SS2.SSS0.Px2.p1.1)
- [S32] [4.3 Quantitative investigation on diverse hardware tasks · 正文段落 54](https://arxiv.org/html/2611.39194v1#S4.F7)
- [S33] [4.3 Quantitative investigation on diverse hardware tasks · 正文段落 55](https://arxiv.org/html/2611.39194v1#S4.T2.3)
- [S34] [4.3 Quantitative investigation on diverse hardware tasks · 正文段落 56](https://arxiv.org/html/2611.39194v1#S4.T2)
- [S35] [4.4 The slow system improves grounding and success assessment · 正文段落 59](https://arxiv.org/html/2611.39194v1#S4.F8)
- [S36] [4.5 Reuse motion references across objects, scenes, and heights · 正文段落 65](https://arxiv.org/html/2611.39194v1#S4.F9.5.1)
- [S37] [5 Conclusion · 正文段落 76](https://arxiv.org/html/2611.39194v1#S5.p1.1)
- [S38] [Appendix B Additional experiments: the fast system · 正文段落 94](https://arxiv.org/html/2611.39194v1#A2.p1.1)
- [S39] [To test whether each component of the learner is needed, we remove one at a time · 正文段落 99](https://arxiv.org/html/2611.39194v1#A2.I1.i4)
- [S40] [Appendix D Additional experiments: the slow system · 正文段落 126](https://arxiv.org/html/2611.39194v1#A4.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/ATLAS Agentic Harness for Whole-Body Intelligence from Human Video.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Scaling humanoid whole-body intelligence is often pursued through large-scale training of vision-language-action (VLA) or world action models (WAMs). We present ATLAS (Agentic Test-time Learning and Adaptation System), an agentic harness that edits human motion for humanoid loco-manipulation from one human video demonstration and one prompt. The harness splits the motion into navigation and interaction phases as specified by a pretrained agent, plans the navigation, and aligns each interaction phase with the target object by its affordance and perceived geometry; a frozen whole-body tracker then follows the edited reference. During execution, online model-based RL mitigates the tracking gap between the edited reference and the robot's motion, while a slow system lets the agent refine the harness's grounding of each scene from robot observations. To the best of our knowledge, ATLAS is the first agentic whole-body intelligence system to achieve this without task-specific robot demonstrations, VLA or WAM training, or task-specific simulation training. We demonstrate ATLAS on a real humanoid performing coordinated whole-body loco-manipulation, including tasks that combine stair traversal with object manipulation, using only onboard sensing. A force loop that estimates the contact force from the arm's joints also extends the harness to force-controlled contact. In both simulation and real-world experiments, ATLAS acquires skills from one human video demonstration and one prompt per task and transfers them across objects and scenes. On real-robot floor picks of three objects, online correction raises success from 25% to 63%. On three whole-body pick tasks of the SIMPLE benchmark, a single human video serves all three tasks, and ATLAS succeeds in 29, 28 and 30 of 30 episodes with onboard sensing, competitive with VLA, WAM and imitation policies fine-tuned on 100 robot demonstrations per task.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39194v1
- Authors: Junli Ren, Kaixiang Yao, Junfeng Long, Tao Huang, Huayi Wang, Yuxiao Chen, Wenhao Ding, Yan Wang, Wenjie Luo, Boris Ivanovic, Ping Luo, Masayoshi Tomizuka, Pieter Abbeel, Marco Pavone, Yuxin Chen, Ran Tian
- Published: 2026-11-29T00:55:22Z
- Age days: 2

</details>
