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
url: "https://arxiv.org/abs/2612.16334v1"
published: "2026-12-10T08:23:51Z"
age_days: 2
score: 27
created: 2026-12-13
concepts: ["机器人学习"]
---

# STARFlow Policy: Learning Robot Actions with Normalizing Flows

> [!summary] 这篇论文到底做了什么（基于摘要）
> STARFlow Policy 用可逆的概率模型一次采样未来几步连续机器人动作，也能算出这段动作的精确概率密度。它可以先说出下一步子任务，再按这段计划采样动作，用两者的联合概率做强化学习。

## 问题

同一个观测和任务可以有多条可行的后续动作序列，策略需要生成一段在时间上协调的命令。如果它还先生成语言计划，强化学习就需要衡量同一份计划和动作在策略更新前后有多可能。摘要没有指出具体旧基线或其失效结果，明确给出的需求是同时做到动作采样和概率计算。

### 用一个例子理解

理解用例（非论文实验）：输入机械臂看到的桌面图像和“把杯子放进托盘”的指令。模型先生成“抓住杯子”的子任务，再以它为条件采样数步连续控制命令。若后续用任务成功奖励更新策略，就回看这次实际采样的计划和动作块在新旧策略下各有多可能。

## 创新点或方法

STARFlow 把未来几步动作当成一个动作块，用可逆 Transformer 块把它映射到简单的随机变量。各块交替按正序和逆序处理时间维，使不同位置能在不同层的自回归计算中获得前后方向的信息。训练时对加噪平滑过的示范最大化精确对数似然，一次前向计算就能给整段动作评分。推理时反转变换来采样。若先生成语言计划，则用计划概率乘上给定计划的动作块密度计算联合策略比，其中密度对应原始采样的动作块。

### 方法如何工作

1. 给定观测和任务，把未来几步连续命令组成一个动作块，保留块内动作的依赖关系。
2. 把加噪的示范动作块送入正反序交替的可逆变换，计算对数似然并训练模型。
3. 推理时可先生成语言子任务，再将随机样本通过逆变换变成连续动作块。
4. 强化学习时对原始采样动作块评分，有计划时也计入计划概率，使新旧策略比较指向同一次采样。

### 必要术语

- 动作块：连续若干步控制命令组成的一段；本文对整段联合建模。
- 归一化流：用可逆变换在简单分布与复杂数据之间往返；本文用正向算密度、逆向采样。
- 联合策略比：同一个已采样计划与动作块在新旧策略下的联合概率之比；本文用它做强化学习更新。

## 证据

摘要报告，在双臂方块交接任务中，以二元奖励微调后，有语言计划和无语言计划的设置都提高了测试成功率。摘要还报告了真机机械臂操作抽屉，以及仿真人形机器人根据本体反馈、结合语言或稀疏运动目标重新规划全身关节目标。摘要没有提供初始成功率、增幅、试验次数、交接任务的平台或外部基线。微调前后结果支持所测交接设置中的改善，无法单独量化语言计划或流结构的贡献。

## 局限

真机抽屉和仿真人形验证的是不同能力。我的待核查问题是动作块采样有多快、多久重规划一次，以及执行时若裁剪或覆盖部分命令，原始样本怎样与奖励对齐。带计划和不带计划都受益于微调，语言计划本身的作用仍需要对照。

- **判断**：值得读到联合策略比的推导和动作块执行协议，因为这两处决定精确密度能否用在实际的闭环学习里。

## 研究关联

如果执行器一次接收多步命令，而强化学习需要回算采样概率，可以在设计策略时直接把动作块当成被采样和评分的单位。再加语言计划时，记住动作密度是以当时生成的计划为条件的，这能让概率比对应实际采样过程。

### 下一步读哪里

先核查动作块长度、重规划频率和逆向采样延迟。再对照联合策略比的公式，看有无计划时分别如何记账，以及采样动作与实际执行动作发生偏差时怎么处理。

- **概念**：机器人学习
- **筛选分数**：27
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/STARFlow Policy Learning Robot Actions with Normalizing Flows.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

We introduce STARFlow Policy, a generative model that uses autoregressive normalizing flows to learn the joint distribution of a robot's next several continuous actions given its observations and task. Building on recent advances in TARFlow-based image generation, we model each action chunk with invertible Transformer blocks that alternate between forward and reverse temporal order. The flow evaluates the exact log-likelihood of a chunk in one pass. We maximize this likelihood end to end on noise-smoothed demonstrations and invert the flow to sample action chunks at inference. With a pretrained vision--language backbone, the model can state its next subtask in words and then sample continuous actions conditioned on that plan within a single autoregressive sequence. For reinforcement learning, we use the plan probability and the conditional density of the chunk as originally sampled to compute a joint policy ratio. On bimanual block handover, fine-tuning with binary rewards improves test success both with and without plans. The same formulation controls a physical arm during drawer manipulation and a simulated humanoid that replans whole-body joint targets from proprioceptive feedback and either a language instruction or sparse motion targets.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16334v1
- Authors: Ruichen Deng, Mutian Tong, Qinyu Zhao, Wanxi Dong, Yong-Hyun Park, Liang Zheng, Lingjie Liu, Jiatao Gu
- Published: 2026-12-10T08:23:51Z
- Age days: 2

</details>
