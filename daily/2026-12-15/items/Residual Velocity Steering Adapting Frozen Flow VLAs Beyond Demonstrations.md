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
url: "https://arxiv.org/abs/2612.18383v1"
published: "2026-12-11T11:47:16Z"
age_days: 3
score: 29
created: 2026-12-15
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习"]
---

# Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations

> [!summary] 这篇论文到底做了什么（基于摘要）
> RVS 不更新机器人策略的参数，只用几条示范记录模型在生成动作时每一步偏向了哪里。实际执行时，它根据眼前场景找出相近示范，用这些偏差修正正在生成的动作。

## 问题

少量示范往往只覆盖工作台的一小块区域。直接照搬示范动作，物体换个位置就可能抓空。重新训练模型又需要额外计算。作者想知道，能否保留原策略根据当前画面调整动作的能力，同时从几条成功示范中学到如何纠偏。

### 用一个例子理解

理解用例（非论文实验）：机器人抓杯子时常停在杯口左边。给它几条正确抓取示范，记录生成过程中各步的偏差。新杯子出现时，模型根据当前画面生成动作，再借用相似示范的修正量，输出针对新位置调整过的抓取轨迹。

## 创新点或方法

流模型从噪声出发，反复预测下一步该朝哪个方向变化，逐渐得到动作。RVS 为每段示范动作和一个固定噪声样本连出一条直线，因此沿线应有的变化速度是已知的。让冻结策略在沿途各步预测速度，用已知速度减去预测速度，就得到一组修正量。离线建库只需前向计算，无需训练，也不用从示范反推对应噪声。部署时，当前观测既用于选取相近示范，也继续输入原策略，修正量在动作生成过程中逐步加入。

### 方法如何工作

1. 给示范动作和固定噪声之间连一条直线，得到各步可计算的参考速度。
2. 让冻结策略预测沿线速度，记录参考值与预测值之差，建成示范残差库。
3. 部署时用当前观测检索相近示范，选择可能适用于眼前场景的偏差记录。
4. 原策略继续依据当前观测生成动作，在各步加入对应修正量，最终输出动作片段。

### 必要术语

- 流策略：通过连续改变噪声样本生成动作的策略；RVS 可以干预其中每一步的变化方向。
- 速度残差：参考变化速度减去模型预测速度；这里修正的是动作生成过程中的变化量，并非机械臂的实际运动速度。
- 冻结策略：参数保持不变的模型；新增示范以外部修正记录的形式发挥作用。

## 证据

摘要报告，每任务使用 3 条示范，在 LIBERO-90 的 6 个任务、9 种分布变化下，RVS 平均成功率为 52.4%，在所测冻结方法中最高。仅修正最终动作达到 49.3%，两者差值的配对置信区间包含零。基础策略较强时，RVS 与 LoRA-Dual 分别为 69.3% 和 65.9%，较弱时分别为 35.6% 和 55.6%。Franka FR3 真机取放中，已针对任务训练的策略加入 3 条示范后，在 3 种摆放条件下从成功 9/30 次升至 22/30 次。

## 局限

作者报告的置信区间意味着，现有结果尚不能确定逐步修正优于只修正终点。真机实验也只覆盖一项取放任务，不能据此推断它能让完全不会该任务的策略学会新技能。

- **判断**：今天最值得精读的一篇，方法可以直接复述和检验，而且结果清楚地提示了何时该尝试纠偏、何时应考虑微调。

## 研究关联

少量示范能否发挥作用，值得先按基础策略的能力分组判断。若模型已经大致会做，只在新位置经常偏一点，可以先试免训练纠偏。若基础能力较弱，摘要中的结果更支持认真考虑微调。

### 下一步读哪里

重点核查相近示范如何检索、多条残差如何合并、修正强度怎样设定。再看终点修正的配对比较，以及基础策略强弱的划分标准。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习
- **筛选分数**：29
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Residual Velocity Steering Adapting Frozen Flow VLAs Beyond Demonstrations.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

A few demonstrations often cover only a small part of the workspace in which a robot must act. We study whether a frozen vision-language-action (VLA) policy can use these demonstrations to correct its actions while continuing to respond to the current scene. We introduce Residual Velocity Steering (RVS), a training-free, inversion-free adaptation method for flow-based policies. For each demonstrated action chunk, RVS constructs a straight path between the chunk and a fixed noise sample. At each denoising step, it stores the difference between the known path velocity and the velocity predicted by the frozen policy. At deployment, the current observation selects nearby demonstrations and conditions the policy as it decodes the corrected action chunk. Building the bank requires only forward passes. With three demonstrations per task, RVS achieved 52.4% mean success across nine distribution shifts on six LIBERO-90 tasks, the highest mean among the frozen methods tested. Applying a residual correction only at the action endpoint reached 49.3%, and the paired confidence interval for the difference included zero. RVS and LoRA-Dual reached 69.3% and 65.9% on tasks with stronger nominal base performance, and 35.6% and 55.6% on tasks with weaker base performance. On a Franka FR3 pick-and-place task, adding a three-demonstration residual bank to a task-trained base policy raised success from 9/30 to 22/30 trials across three placement conditions.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18383v1
- Authors: Xinghua Guo, Tianxiao Bao, Xinrong Zheng, Mengyuan Zhang, Shibo He
- Published: 2026-12-11T11:47:16Z
- Age days: 3

</details>
