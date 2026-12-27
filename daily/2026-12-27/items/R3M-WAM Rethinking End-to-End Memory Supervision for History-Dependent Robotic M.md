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
url: "https://arxiv.org/abs/2612.40741v1"
published: "2026-12-24T10:44:41Z"
age_days: 2
score: 37
created: 2026-12-27
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> R3M-WAM 研究为什么机器人明明有记忆，遇到相似画面时仍会选错动作。它让记忆额外承担预测动作表示和未来特征的任务，给模型更明确的理由去保留影响后续决策的往事。

## 问题

同一幅画面可能对应不同的操作历史，因此正确动作也不同。许多策略靠学习如何从噪声中恢复动作来训练，加入记忆后仍沿用这个目标。模型可能学会在相似画面下生成几种常见动作，却没有学会根据此前经历选出这一次该做的动作。

### 用一个例子理解

理解用例（非论文实验）：机器人先看到指示灯闪向左侧或右侧，灯熄灭后面对两个相同抽屉。策略需要把闪灯方向记到下一段动作，结合此刻画面选择对应抽屉，并预测打开后的观察特征。

## 创新点或方法

作者在预训练的 VLA 或 WAM 策略上加入固定大小的循环状态，每执行到一段动作的边界就更新记忆。下游训练时，除了原有动作学习，还要求辅助分支结合当前观察和记忆，预测潜在动作与未来特征。这样，记忆保留了什么也会影响辅助预测的训练误差。适配在一次下游后训练或任务微调中完成。推理时在线更新记忆，辅助分支是否仍需运行，摘要未说明。

### 方法如何工作

1. 把交互经历逐段写入固定大小的循环状态，让较早发生的事件能够影响后续动作。
2. 在动作段边界更新状态，使记忆跟随实际交互变化，同时保持固定的存储规模。
3. 训练时把当前观察与记忆一起交给辅助分支，预测动作表示和未来特征，为记忆提供额外学习信号。
4. 运行时持续更新记忆，让策略有机会区分画面相似但历史不同的情形。具体如何把记忆输入动作生成器，摘要只说明到此。

### 必要术语

- 动作去噪：学习从带噪的动作表示中恢复目标动作；本文讨论这种训练信号能否充分教会模型使用历史。
- 循环状态：每次根据新信息改写的一份固定大小的记录；用于积累交互历史。
- 潜在动作：用内部特征表达的动作信息；作为额外预测目标，具体编码方式摘要未交代。
- 未来特征：对后续观察或状态的特征表示；用于鼓励记忆保留有助于预判后续变化的信息。

## 证据

摘要报告在仿真和真实机器人上进行了依赖记忆的决策与操作实验，并称表现较好。没有给出具体任务、对比策略、评价指标、成功率或各辅助目标的消融结果。因此目前能确认测试覆盖了两类环境，尚无法判断相对仅用动作去噪训练的记忆策略改善多少。

## 局限

辅助目标也可能仅凭当前画面就能预测。若打乱历史后成绩几乎不变，就很难把收益归因于记忆的正确使用。输入材料没有提供这类检验结果。

- **判断**：值得细读训练目标和记忆消融，尤其适合用来理解记忆模块为什么可能学不到有用信息，效果强弱暂时保留判断。

## 研究关联

给策略增加历史输入之前，值得先问训练任务是否真的要求它使用历史。一个实用的检验办法是构造当前画面相近、过去经历不同、正确动作相反的成对样本，观察策略是否随历史改变选择。

### 下一步读哪里

先查潜在动作的训练标签如何获得、未来特征取自多远之后，再看是否有固定主干和记忆容量、仅改变辅助监督的对照，以及遮蔽历史后的表现。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：37
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/R3M-WAM Rethinking End-to-End Memory Supervision for History-Dependent Robotic M.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history. Many existing vision-language-action (VLA) and world-action model (WAM) policies learn action generation primarily through action-denoising objectives (e.g., diffusion or flow matching), and memory-augmented extensions often inherit these objectives when fine-tuned end-to-end. However, policies trained with these objectives may fit the aggregate action distribution associated with similar observations without adequately resolving history-dependent action choices. This suggests a potential supervision mismatch: action denoising alone may provide an insufficient training signal for learning to extract, retain, and utilize decision relevant memory. We present R3M-WAM (Rethinking Recurrent and Real-Time Memory), a lightweight memory-adaptation framework that strengthens memory learning in pretrained VLA and WAM policies through non-denoising auxiliary supervision, instantiated in this work as latent-action prediction and future-feature prediction. Its fixed-size recurrent state aggregates interaction history through online updates at action-chunk boundaries. The auxiliary branches predict these targets from cur- rent observations and accumulated memory. Designed for plug-and-play integration with large-scale pretrained VLA and WAM policies, R3 M-WAM integrates memory learning into a single stage of downstream post-training or task-specific fine-tuning. Experiments in simulation and on real robots demonstrate strong performance in memory-dependent decision-making and robotic manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40741v1
- Authors: Yiqi Deng, Jiafeng Xu, Haoming Xu, Xiaowen Chang, Xiurui Guo, Yaqing Xu, Hao Dong
- Published: 2026-12-24T10:44:41Z
- Age days: 2

</details>
