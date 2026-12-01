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
url: "https://arxiv.org/abs/2611.39990v1"
published: "2026-11-29T19:10:47Z"
age_days: 1
score: 32
created: 2026-12-01
concepts: ["智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> S-JEPA 直接问模型在当前观测和一组候选动作下，指定目标有多可能出现。它用去噪预测器给目标打分，每个候选只做一次前向计算。

## 问题

常见规划器先为每个候选动作推演终点，再比较终点和目标图像的特征距离。距离能衡量像不像，却难表示目标在这些动作下有多可能发生，尤其是同一动作可能产生多种结果时。它还固定了比较尺度，并为每个候选付出一次推演的成本。

### 用一个例子理解

理解用例（非论文实验）。机械臂看到一个方块，接到把它推入槽中的指令。规划器把当前观测、指令和每组候选推法交给预测器；预测器给各组动作一个达成目标的分数，机器人据此选择推法。

## 创新点或方法

训练时，预测器从带噪的目标表示恢复干净目标，同时接收候选动作条件。作者用去噪分数匹配把目标处的预测目标与条件负对数似然的上界联系起来，并把手写距离解释为最高噪声层的那一项。噪声级别控制打分分辨率，训练时预测的时间跨度约束规划范围。推理时，把指定目标直接送进预测器，为每组动作算一个能量分数。不同视角和语言条件可合入同一个分数。摘要未说明实际打分选用哪些噪声层，以及动作候选如何生成。

### 方法如何工作

1. 把训练中的未来观测编码成目标特征，再加噪，构造不同精度下的恢复任务。
2. 让预测器结合当前观测和动作恢复干净目标，使预测反映候选动作对未来的约束。
3. 规划时在指定目标处评估各动作候选，按能量分数选择动作。

### 必要术语

- 联合嵌入世界模型：在特征空间里建模当前观测与未来观测；这里用它评估候选动作能否带来指定目标。
- 去噪分数匹配：通过带噪数据上的去噪任务学习概率分布的信息；论文用它把预测目标和条件似然联系起来。

## 证据

据摘要，CALVIN 验证窗口中，冻结视频编码器的 S-JEPA 只用指令完成 63%，目标图像距离方案为 31%。动作未唯一确定未来的测试为 0.86 对 0.38。直接从已发布导航模型读出的能量分数，在约 1/40 的时间达到官方推演规划器的误差，在 PointMaze 用约 1/16 的时间达到 DINO-WM 规划器的表现。真机机械臂目标图像试验中，S-JEPA 完成 85/100，手写距离完成 60/100，键入指令时完成 94/100。

## 局限

摘要单独报告了机械臂真机结果，导航的计时倍率应按各自环境理解。CALVIN 对比同时换了评分方法和目标输入，单凭这组数字无法分离两者的影响。我会核查相同目标、候选预算和编码器下的对照。

- **判断**：值得细读似然上界怎样变成一次前向的分数，再看同条件消融能否解释性能差距。

## 研究关联

如果规划器在大量候选上反复推演，而你关心的是能否到达一个已知目标，可以检查世界模型是否已经学到了可直接读取的目标分数。这也让多种可能未来的任务有了比终点相似度更贴切的打分对象。

### 下一步读哪里

重点核查理论上界与实际单次前向之间如何衔接、图像和语言项如何组合，以及导航计时是否计入候选生成与编码。

- **概念**：智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Planning as Likelihood Evaluation A Score-Based Theory of Joint-Embedding World.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Joint-embedding world models predict the future in representation space, and a robot plans with them by scoring imagined outcomes against a goal. The score is written by hand: a distance between the latent rolled out to the horizon and the goal latent. It treats an implausible goal like a likely one, sees the goal at one fixed scale, accepts only image goals, and costs a rollout per candidate. We take a different view of the same model. Under denoising score matching, the predictor's objective at a goal bounds the negative log-likelihood of that goal under the candidate actions, and the hand-written distance is this bound's term at the highest noise level. Planning is then likelihood evaluation: one forward pass per candidate, with no rollout and no distance function. The noise level sets the resolution of the cost, the training horizon sets its range, and goals multiply, so an image, several views and a language instruction condition one energy. The same reading says how to train the predictor: predict the clean target at the noise levels where the actions are read. The resulting model, S-JEPA, plans CALVIN manipulation through a frozen video encoder from the instruction alone, completing 63% of the validation windows against 31% for the hand-written distance from a goal image. Where the actions leave the future undetermined, it reaches the goal in 0.86 of instances against 0.38. Read from the released navigation world model without training, the energy reaches the official rollout planner's error in a fortieth of its time, and on PointMaze it matches the DINO-WM planner in a sixteenth. On a real robot arm it completes 85 of 100 trials from a goal image against 60 for the hand-written distance, and 94 from typed instructions.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39990v1
- Authors: Junyi Hu, Zhewen He, Shuaihang Yuan, Haomian Huang, Jiazhao Liang, Zhenhua Li, Yi Fang
- Published: 2026-11-29T19:10:47Z
- Age days: 1

</details>
