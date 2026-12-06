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
url: "https://arxiv.org/abs/2612.06252v1"
published: "2026-12-03T18:43:37Z"
age_days: 2
score: 47
created: 2026-12-06
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Agentic Data Curation（ADC）让编程智能体根据学生策略的失败，回头改生成示范的教师程序。每轮用新示范重训，再跑任务看学生是否真的学会。

## 问题

仿真教师能读取物体精确位姿和接触状态，学生只能用部署时提供的观测。教师可能用学生看不到的计时信号决定何时抓取，也可能在相似画面下选不同抓法，或示范一条稍微偏离就会失败的路径。多重复这些轨迹，未必补得上缺失的判断和恢复动作 [S4](https://arxiv.org/html/2612.06252v1#S1.p2.1) [S5](https://arxiv.org/html/2612.06252v1#S1.p3.1) [S6](https://arxiv.org/html/2612.06252v1#S1.p4.1)。

### 用一个例子理解

理解用例（非论文实验）。机械臂要把积木放入窄槽。学生常在积木偏斜后继续下压，智能体据此修改教师的采集程序，加入偏斜时先抬起、重新对准再下放的示范。用新数据重训后，输出一版学生策略，再到新摆放位置检查它是否会纠偏。

## 创新点或方法

以往工程师看失败轨迹、猜原因、改示范、再重训。ADC 把这轮工作交给编程智能体：先用 GaP 写仿真教师，收集成功轨迹并训练初始学生，再根据学生实际执行时的失败，改动作策略、采样或训练配方。算法固定，但可以改训练长度、检查点和每次连续执行的动作数。部署时由学生根据自身观测出动作，编程智能体的改写循环发生在开发阶段 [S7](https://arxiv.org/html/2612.06252v1#S1.p5.1)[S17](https://arxiv.org/html/2612.06252v1#S3.p1.1) [S18](https://arxiv.org/html/2612.06252v1#S3.p2.1) [S19](https://arxiv.org/html/2612.06252v1#S3.SS1.p1.1) [S20](https://arxiv.org/html/2612.06252v1#S3.SS2.p1.1) [S21](https://arxiv.org/html/2612.06252v1#S3.SS4.p1.1)。

### 方法如何工作

1. 用仿真真值写出能完成任务的教师程序，得到可重复采集的示范来源。
2. 记录成功轨迹，拿学生部署时可用的观测和教师动作训练初始策略。
3. 让学生实际跑任务，检查它在哪些观测和动作之后失败，由此形成具体的修改假设。
4. 改教师、采样或训练设置并重训，比较新策略的任务成功率，达到目标或用完预算后提交。

### 必要术语

- 特权代码：可直接读仿真真值的程序；在本文中负责执行任务并生成示范。
- 师生性能差距：教师与模仿它的学生之间的成功率差；在本文中用来诊断示范是否容易学。
- GaP：把感知和运动模块组织成图的 Python 程序；在本文中是智能体编写和修改教师的形式。

## 证据

在四个 MimicGen 仿真任务上，教师成功率至少 97%，同样训练流程下得到的 ACT 学生只有 10–69%；每套训练数据包含 1,000 条示范，测试用 200 个留出场景 [S13](https://arxiv.org/html/2612.06252v1#S2.F2) [S14](https://arxiv.org/html/2612.06252v1#S2.SS2.p1.1)。正文报告，相对基准数据及其配方，11 个单任务的平均成功率从 34.5% 升至 98.0%，两套多任务 VLA 的 15 项任务从 63.5% 升至 94.7% [S11](https://arxiv.org/html/2612.06252v1#S1.I1.i3)。真机零样本插盘和放胶带分别成功 20/20、19/20，训练用的是各自的仿真数字孪生 [S24](https://arxiv.org/html/2612.06252v1#S4.SS2.SSS0.Px3.p1.1) [S25](https://arxiv.org/html/2612.06252v1#S4.T4) [S26](https://arxiv.org/html/2612.06252v1#S4.T4.4.1)。

## 局限

固定训练的 MimicGen 对照支持数据本身会影响学生表现。完整 ADC 同时改数据和训练配方，整体增益无法单独归给某次代码修改。作者记录了一次由胶带滑进夹爪引发的真机失败 [S24](https://arxiv.org/html/2612.06252v1#S4.SS2.SSS0.Px3.p1.1)。我会再核查多轮提交可见的留出分数之外是否还有一次性终测 [S37](https://arxiv.org/html/2612.06252v1#A2.SS0.SSS0.Px3.p1.1)，以及训练预算能否与基准对齐。

- **判断**：值得读到 Coffee 的逐轮干预和最终配方，可以看到一次失败怎样变成可验证的数据修改。

## 研究关联

挑示范时可以直接检查一件事：学生在出错前看到的线索，足不足以决定下一步？如果能改数据生成器，就能统一有歧义的动作，或者专门生成从轻微偏差中恢复的轨迹，再用学生的执行结果验收。

### 下一步读哪里

先看 Coffee 一轮中怎样调整抓取角度、执行步数和带噪采样 [S27](https://arxiv.org/html/2612.06252v1#S4.F5)，再对照初始与最终配方 [S29](https://arxiv.org/html/2612.06252v1#S5.T5) [S30](https://arxiv.org/html/2612.06252v1#S5.T5.4) [S31](https://arxiv.org/html/2612.06252v1#S5.SS3.p1.1) [S32](https://arxiv.org/html/2612.06252v1#S5.SS3.p2.1) [S33](https://arxiv.org/html/2612.06252v1#S6.SS0.SSS0.Px1.p1.1) [S34](https://arxiv.org/html/2612.06252v1#A1.p1.1) [S35](https://arxiv.org/html/2612.06252v1#A1.T6) [S36](https://arxiv.org/html/2612.06252v1#A1.T6.4.1)。用 [S23](https://arxiv.org/html/2612.06252v1#S4.SS1.SSS0.Px2.p1.1)[S37](https://arxiv.org/html/2612.06252v1#A2.SS0.SSS0.Px3.p1.1) 核对开发评估、提交反馈与最终分数的关系，并查哪些改动有单独对照。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：47
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.06252v1
- 获取时间：2026-12-06T00:10:09.037900+00:00
- [S1] [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates · 正文段落 1](https://arxiv.org/html/2612.06252v1#abstract1.1)
- [S2] [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates · 正文段落 2](https://arxiv.org/html/2612.06252v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.06252v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.06252v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.06252v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.06252v1#S1.p4.1)
- [S7] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.06252v1#S1.p5.1)
- [S8] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.06252v1#S1.p6.1)
- [S9] [1 Introduction · 正文段落 10](https://arxiv.org/html/2612.06252v1#S1.I1.i1)
- [S10] [1 Introduction · 正文段落 11](https://arxiv.org/html/2612.06252v1#S1.I1.i2)
- [S11] [1 Introduction · 正文段落 12](https://arxiv.org/html/2612.06252v1#S1.I1.i3)
- [S12] [2.1 Robot Policies Trained by Privileged Code · 正文段落 13](https://arxiv.org/html/2612.06252v1#S2.SS1.p1.1)
- [S13] [2.2 The Teacher–Student Performance Gap · 正文段落 14](https://arxiv.org/html/2612.06252v1#S2.F2)
- [S14] [2.2 The Teacher–Student Performance Gap · 正文段落 15](https://arxiv.org/html/2612.06252v1#S2.SS2.p1.1)
- [S15] [2.3 Addressing the Teacher–Student Performance Gap · 正文段落 16](https://arxiv.org/html/2612.06252v1#S2.SS3.p1.1)
- [S16] [2.3 Addressing the Teacher–Student Performance Gap · 正文段落 17](https://arxiv.org/html/2612.06252v1#S2.SS3.p2.1)
- [S17] [3 Agentic Data Curation · 正文段落 18](https://arxiv.org/html/2612.06252v1#S3.p1.1)
- [S18] [3 Agentic Data Curation · 正文段落 19](https://arxiv.org/html/2612.06252v1#S3.p2.1)
- [S19] [3.1 Writing the Privileged Code (Teacher) · 正文段落 22](https://arxiv.org/html/2612.06252v1#S3.SS1.p1.1)
- [S20] [3.2 Collecting Demonstrations and Training Policies · 正文段落 28](https://arxiv.org/html/2612.06252v1#S3.SS2.p1.1)
- [S21] [3.4 Refining Code, Data and Training · 正文段落 34](https://arxiv.org/html/2612.06252v1#S3.SS4.p1.1)
- [S22] [4 Experiments and Results · 正文段落 35](https://arxiv.org/html/2612.06252v1#S4.p1.1)
- [S23] [Three policies and evaluation protocol. · 正文段落 37](https://arxiv.org/html/2612.06252v1#S4.SS1.SSS0.Px2.p1.1)
- [S24] [Q3: Can Agentic Data Curation transfer to the real world? · 正文段落 40](https://arxiv.org/html/2612.06252v1#S4.SS2.SSS0.Px3.p1.1)
- [S25] [Q3: Can Agentic Data Curation transfer to the real world? · 正文段落 41](https://arxiv.org/html/2612.06252v1#S4.T4)
- [S26] [Q3: Can Agentic Data Curation transfer to the real world? · 正文段落 42](https://arxiv.org/html/2612.06252v1#S4.T4.4.1)
- [S27] [Q3: Can Agentic Data Curation transfer to the real world? · 正文段落 43](https://arxiv.org/html/2612.06252v1#S4.F5)
- [S28] [Observability. · 正文段落 53](https://arxiv.org/html/2612.06252v1#S5.SS2.SSS0.Px1.p1.1)
- [S29] [5.3 Intervening on the Code, the Data and the Training · 正文段落 64](https://arxiv.org/html/2612.06252v1#S5.T5)
- [S30] [5.3 Intervening on the Code, the Data and the Training · 正文段落 65](https://arxiv.org/html/2612.06252v1#S5.T5.4)
- [S31] [5.3 Intervening on the Code, the Data and the Training · 正文段落 66](https://arxiv.org/html/2612.06252v1#S5.SS3.p1.1)
- [S32] [5.3 Intervening on the Code, the Data and the Training · 正文段落 67](https://arxiv.org/html/2612.06252v1#S5.SS3.p2.1)
- [S33] [Imitation learning and demonstration quality. · 正文段落 69](https://arxiv.org/html/2612.06252v1#S6.SS0.SSS0.Px1.p1.1)
- [S34] [Appendix A Experiments and Default Recipes · 正文段落 75](https://arxiv.org/html/2612.06252v1#A1.p1.1)
- [S35] [Appendix A Experiments and Default Recipes · 正文段落 76](https://arxiv.org/html/2612.06252v1#A1.T6)
- [S36] [Appendix A Experiments and Default Recipes · 正文段落 77](https://arxiv.org/html/2612.06252v1#A1.T6.4.1)
- [S37] [Evaluation submission and stopping. · 正文段落 85](https://arxiv.org/html/2612.06252v1#A2.SS0.SSS0.Px3.p1.1)
- [S38] [Appendix C What the Agents Changed, per Experiment · 正文段落 87](https://arxiv.org/html/2612.06252v1#A3.p1.1)
- [S39] [Appendix C What the Agents Changed, per Experiment · 正文段落 88](https://arxiv.org/html/2612.06252v1#A3.T8)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Agentic Data Curation Coding Agents Can Train Policies to Privileged-Code Succes.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success. We find that agents can autonomously discover and fix subtle data flaws such as long pauses, ambiguous strategies and error-prone motions. Across 25 tasks on nine benchmarks, with policies from state-based BC-RNN to the vision-language-action models SmolVLA and $π_{0.5}$, average robot policy success on the eleven single tasks rises from 34.5% with the benchmarks' published data and training recipes to 98.0% with Agentic Data Curation, and some policies trained in simulation can transfer to real robots zero-shot.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06252v1
- Authors: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen, Uksang Yoo, Yuke Zhu, Linxi Fan, Spencer Huang, Ken Goldberg
- Published: 2026-12-03T18:43:37Z
- Age days: 2

</details>
