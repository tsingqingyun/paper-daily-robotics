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
url: "https://arxiv.org/abs/2612.17896v1"
published: "2026-12-11T02:51:12Z"
age_days: 3
score: 31
created: 2026-12-15
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> MCL-VLA 让自动驾驶模型一次给出几条符合当前路况的轨迹，再从中选一条执行。训练时让最接近专家示范的候选负责学这条轨迹，结果不同候选自发形成了快、中、慢的分工。

## 问题

同一段路上，早点刹车和稍晚刹车可能都合理，但训练数据通常只记录专家实际选择的那条轨迹。直接模仿会把其他选择藏在模型里。思维链可以讨论备选动作，最终仍只回归一条轨迹。固定轨迹库让所有场景共用一套选项，扩散或流匹配采样又可能反复生成很相似的路线，难以检查模型到底考虑过哪些选择。

### 用一个例子理解

理解用例（非论文实验）：前车接近路口并开始减速。模型根据车载图像同时给出提前缓刹、保持片刻再减速和较快跟进的轨迹，再给各条轨迹打分，选出提前缓刹的方案交给车辆执行。

## 创新点或方法

作者在模型输入序列末尾加入一小组可学习的查询，让它们在同一次前向计算中分别预测轨迹。训练时，对每个样本找出最贴近专家轨迹的候选，让它承担相应的轨迹拟合损失。其他候选有机会去适应不同样本，不必全部追向同一个答案。推理时没有专家轨迹可供比较，模型用同时计算出的评分选择执行方案。摘要没有说明评分目标如何构造。

### 方法如何工作

1. 把当前场景信息交给多个可学习查询，让每个查询生成一条随路况变化的候选轨迹。
2. 训练时将候选与专家轨迹比较，由最接近的候选承担拟合任务，给其他候选保留学习不同驾驶方式的空间。
3. 同一次前向计算还产生候选评分，使模型在没有专家答案的情况下也能做选择。
4. 执行选中的轨迹，并在下一步根据更新后的场景重新生成和比较候选。

### 必要术语

- 多选择学习：允许模型为同一输入给出多个答案；让不同候选有机会分别学会不同驾驶方式。
- 赢家通吃损失：让最符合当前示范的候选承担轨迹拟合损失；减少所有候选收敛到相同预测的压力。
- 闭环评测：车辆的动作会改变下一步看到的场景；用于观察连续决策累积后的驾驶表现。

## 证据

摘要报告，在闭环 Bench2Drive 上，MCL-VLA 的驾驶分数和成功率均居仅用图像的 VLA 首位。在 Fail2Drive 上，其泛化表现也在仅用图像的方法中最好。相对单轨迹模型，每步耗时只增加 4%。作者还报告了在 AlpaSim 重建真实场景中的零样本迁移，使用真实驾驶数据微调后进一步改善。摘要未给出各项绝对分数和领先幅度。

## 局限

快、中、慢是作者观察到的分工，不能据此推断模型也能稳定覆盖让行、绕行等不同意图。AlpaSim 使用真实场景重建，执行评估仍在仿真中，不能直接说明真实道路上的安全性。

- **判断**：值得细读候选训练和评分机制，尤其要看评分器能否把候选中已有的好方案真正选出来。

## 研究关联

把生成候选和选择候选分开后，驾驶失败可以追问得更具体：模型有没有提出过合适的轨迹？如果有，为什么没选中？这两类错误需要改动的训练环节不同。

### 下一步读哪里

先核查判定获胜轨迹用的距离和评分监督来源，再找候选中最佳轨迹与实际选中轨迹的表现差距。还值得检查速度分工在不同路况下是否稳定，以及增加候选数量后延迟如何变化。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/MCL-VLA Multiple Choice Driving with Vision-Language-Action Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

A driving policy must commit to one trajectory at every step, often in ambiguous scenes where several behaviors are valid (e.g., braking now or a bit later). Most driving vision-language-action models (VLAs) predict this trajectory directly, imitating one expert per frame. The alternatives then stay implicit: the model does not compare them before acting, and its choice cannot be inspected. Prior work makes them explicit only in part. Chain-of-thought models can reason about alternatives but still regress a single action. Anchor-based planners score a large vocabulary of trajectories, fixed offline and identical in every scene. Diffusion and flow-matching heads sample a learned density with no guarantee of diverse samples or of identifiable modes. We introduce MCL-VLA, a driving VLA trained with Multiple Choice Learning: a short suffix of learnable queries predicts several trajectories in the same forward pass, while a winner-takes-all loss turns them into anchors that adapt to the scene. Scoring queries, read in the same pass, choose the trajectory to execute, for only 4% more time per step than a single-trajectory model. Without supervision on their roles, the hypotheses specialize by speed (fast, medium and slow), so the model's alternatives can be named and inspected. On the closed-loop Bench2Drive benchmark, MCL-VLA reaches the highest driving score and success rate among image-only VLAs. It also generalizes best among image-only methods in Fail2Drive, and transfers zero-shot to real-world scenes reconstructed in AlpaSim, where fine-tuning on real drives improves it further. Code and checkpoints will be released.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17896v1
- Authors: Amaia Cardiel, Monika Wysoczańska, Sara Meziane, Ellington Kirby, Éloi Zablocki, Elias Ramzi, Eric Gaussier
- Published: 2026-12-11T02:51:12Z
- Age days: 3

</details>
