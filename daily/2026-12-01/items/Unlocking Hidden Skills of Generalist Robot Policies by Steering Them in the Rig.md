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
url: "https://arxiv.org/abs/2611.39249v1"
published: "2026-11-29T02:26:49Z"
age_days: 2
score: 32
created: 2026-12-01
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction

> [!summary] 这篇论文到底做了什么（基于摘要）
> CDS 帮机器人把原本很少采到的正确动作选出来。它从已有数据学出可复用的动作转向方向，在推理的每个去噪步骤都施加小偏移。

## 问题

通才机器人可能会抓取，却反复伸向错的物体或放错位置。先前方法尝试改采样初始噪声，但目标动作在原策略里概率很低时，能到达它的起点也很少，换起点难以充分改变结果。

### 用一个例子理解

理解用例（非论文实验）。桌上并排放着两个杯子，策略习惯伸向左边。把右杯的位置交给 CDS，系统选出相应偏移，在动作逐步成形时把伸手轨迹往右引，最后输出朝右杯伸手的动作。

## 创新点或方法

CDS 从已有训练数据中无监督地学习动作表示的偏移方向，无需额外标签或更新原策略权重。推理时，人或视觉语言模型先提供目标位置，系统据此挑选方向，在每一步去噪时修改动作表示。原来要靠少见的初始噪声才能走到的动作，现在可以在生成途中逐步转过去。摘要未交代方向的具体学习目标，也未说明选中多个方向时怎样组合。

### 方法如何工作

1. 从已有数据学习能稳定改变动作预测的表示偏移，以便跨场景复用。
2. 读入人或视觉语言模型给出的目标位置，选择有助于靠近目标的方向。
3. 在每次去噪更新中加入偏移，让动作在成形途中逐步转向指定目标。

### 必要术语

- 流匹配空间：策略把噪声逐步变成动作时使用的中间表示；CDS 在这里修改采样路径。
- 引导方向：对动作表示施加的一种可复用偏移；它让预测在不同场景里沿类似方向变化。

## 证据

摘要报告，在留出的 LIBERO 任务上，CDS 跨视觉语言动作策略和世界动作模型达到原策略成功率的 3.7–7.8 倍。RoboLab-120 的任务成功率相对提高 25%。真实 Franka 机械臂的分数从 32% 升至 79%。摘要未给出 LIBERO 各组的绝对成功率、真机试次数和评分定义。这些结果表明偏移能改善所测策略的任务表现，适用范围仍取决于原策略和目标定位。

## 局限

摘要单列了 Franka 真机结果，基准上的相对倍数不能直接换算成真机收益。摘要也未说明各结果用人工还是模型提供的目标位置。我会核查输入有偏差时的敏感性，以及固定目标和采样预算后，逐步引导相对只改初始噪声贡献多少。

- **判断**：值得读到方向学习和逐步引导的消融，尤其是那些基础策略几乎总抓错、引导后才抓对的任务。

## 研究关联

遇到抓取动作看起来正常、却总选错物体的策略时，可以先把问题当作动作选择来诊断。如果基础策略已经能偶尔做对，而且目标位置能可靠给出，就有理由试试直接干预采样过程。

### 下一步读哪里

先查训练数据怎样形成学习方向所需的对照，再看推理时如何从目标位置选方向、偏移在哪些采样步注入，以及人工和自动定位有没有分开报告。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Rig.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Generalist robot policies learn manipulation skills across many scenes, but can repeatedly produce the wrong motion when a task requires reaching a different object or destination. Often the policy can produce the needed motion but does not choose it. Steering adjusts a policy toward a desired outcome at test time, interactively or autonomously, but earlier methods act on the initial noise of the policy's sampler and struggle to change the action distribution sufficiently. We show that a correct action that is unlikely in the policy's distribution is reached from the noise only by a rare sample, while a small push at every denoising step reaches it directly. We introduce Contrastive Direction Steering (CDS), an unsupervised method that learns reusable steering directions in the flow matching space from existing training data, without labels or weight updates. Each direction is an offset to the policy's action representations that changes its predictions consistently across scenes. At inference, a target position from a person or a vision-language model determines which directions are applied. Across vision-language-action policies and world action models, CDS achieves 3.7 to 7.8 times the base-policy success rate on held-out LIBERO tasks, improves task success by 25% relative on RoboLab-120, and raises the score on a real Franka arm from 32% to 79%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39249v1
- Authors: Ahmet Berke Gokmen, Atakan Topcu, Fiona Ryan, Yutong Bai, Sergey Levine, Trevor Darrell
- Published: 2026-11-29T02:26:49Z
- Age days: 2

</details>
