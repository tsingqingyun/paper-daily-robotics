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
url: "https://arxiv.org/abs/2612.28983"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 34
created: 2026-12-25
concepts: ["智能体 Agent", "世界模型"]
---

# Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

> [!summary] 这篇论文到底做了什么（基于摘要）
> Pelican-Sim 2.0 接收动作或指令，预测接下来会看到什么。它把整体移动和局部操作分别表示成可以组合的视频，还会找回早先见过的物体和场景，帮助生成连续画面。

## 问题

在真机上反复尝试候选动作很贵。用生成模型模拟时，一旦机器人边走边操作，画面变化就同时来自视角移动和物体运动。不同来源的视频又未必同时标注这两种动作。机器人绕一圈回来，关键物体还可能早已离开模型最近能看到的画面。

### 用一个例子理解

理解用例（非论文实验）：输入是厨房画面和“向右移动，同时把抽屉拉开”的动作。模型结合视角平移与抽屉运动生成后续画面。机器人转身再回来时，检索先前的抽屉视图，帮助预测此刻应看到的开合状态。

## 创新点或方法

作者把移动与操作都表达成视觉动作视频，让三路扩散 Transformer 联合预测两类动作叠加后的画面。训练分阶段进行，先从通用和具身视频学习画面如何变化，再用跨领域多任务监督分别学习两种控制，最后用两类动作都有标注的移动操作轨迹学习它们如何相互影响。推理时，AKM 从较早的观察中找回相关视图，供生成过程参考。摘要未说明三路各自的输入或检索依据。

### 方法如何工作

1. 从来源不同的视频学习视觉变化，给后续动作控制提供基础。
2. 利用各领域已有的动作监督分别学习移动和操作，使两种控制可以单独使用。
3. 用联合标注轨迹训练两类控制同时出现时的预测，处理视角和物体一起变化的情况。
4. 生成后续画面时检索相关历史视图，补回近期观察中已经看不到的信息。

### 必要术语

- 视觉动作视频：用一段画面表达动作随时间怎样发生；本文用它把移动和操作放进可组合的表示中。
- 分解控制：先分别学习不同动作怎样影响画面；这样能利用只提供部分动作标注的数据。
- AKM：按当前需要找回早先关键画面的记忆模块；它给生成模型补充较远的场景信息。

## 证据

据摘要，WorldOracle 的 5 种设置中，SV Score 比列出的最强基线高 5.53 至 10.53 分。HTEWorld 的 EWMScore 为 64.50，比 WEM（Wan2.2）高 3.02 分。WorldSimProbe 的 RoboTwin T2、T3 上，RMFA 在受比较模型中最高。TriWorldBench 官方榜单上，三视角一致性与任务对齐分别以 87.68 和 87.65 居首。这些结果支持多项模拟评测上的领先表现，摘要未给出各指标的计算细节。

## 局限

生成画面与指令相符，仍可能把接触、滑动或遮挡后的状态预测错。我会核查模型给候选动作排出的优劣顺序与真机结果是否一致，以及单独关闭 AKM 后长序列表现如何。

- **判断**：值得细读分阶段训练和记忆检索，若准备用它筛选真机策略，还要追查模拟预测与真实执行的对应证据。

## 研究关联

当大量数据只标了移动或只标了操作时，可以先用它们分别学习控制，再把昂贵的联合标注用在两类动作相互影响的片段上。值得检验的是，这样能节省多少联合标注。

### 下一步读哪里

先查两种动作视频如何编码与同步，再看联合标注轨迹的用量。读 AKM 时重点核查同一物体有多个历史状态时怎样选帧，避免旧画面覆盖新变化。

- **概念**：智能体 Agent 世界模型
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Pelican-Sim 2.0 A Unified World Model Simulator for Open-World Embodied Interact.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.28983v2 Announce Type: replace Abstract: Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation. We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer. A three-stage training strategy progressively adapts visual dynamics to general and embodied videos, learns factorized controls through cross-domain multi-task supervision, and models their coupled effects using jointly annotated mobile-manipulation trajectories. Our Agentic Keyframe Memory (AKM) module retrieves earlier views of relevant scenes and objects to guide generation beyond the recent observation window. Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65). Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points. We will release our training code and model weights.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28983
- Authors: Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding, Yi Zhang, Yuhang Huang, Lingfeng Tan, Junwei Liao, Zebin Huang, Wei Li, Ke Cheng, Han Dong, Yijie Tang, Yong Dai, Jian Tang, Xiaozhu Ju
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
