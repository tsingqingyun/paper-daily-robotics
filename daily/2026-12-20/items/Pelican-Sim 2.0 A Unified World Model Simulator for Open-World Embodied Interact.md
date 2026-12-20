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
url: "https://arxiv.org/abs/2612.28983v1"
published: "2026-12-17T15:52:42Z"
age_days: 2
score: 34
created: 2026-12-20
concepts: ["智能体 Agent", "世界模型"]
---

# Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

> [!summary] 这篇论文到底做了什么（基于摘要）
> Pelican-Sim 2.0 预测机器人移动和操作物体之后，眼前的场景会怎么变化。它把整体移动和局部操作分别表示成可组合的视频，再从历史画面中找回相关场景，帮助模型记住离开视野的物体。

## 问题

固定位置的机械臂操作主要涉及局部变化，但移动机器人可能一边前进一边伸手拿东西，摄像机和物体同时在动。不同来源的视频又未必包含相同的动作标注。随着交互变长，模型还可能忘记之前看过的房间和物体，导致返回原处时生成的画面前后矛盾。

### 用一个例子理解

理解用例（非论文实验）：机器人先经过放着蓝杯子的桌子，转身取托盘后再回来。模型根据移动和伸手动作预测接近桌面的画面，同时找回此前看到蓝杯子的关键帧，生成机器人把杯子放上托盘的后续视频。

## 创新点或方法

作者把全局移动和局部操作分别编码为视觉动作视频，让三流扩散 Transformer 联合预测两类动作造成的画面变化。训练分三阶段，先从通用和具身视频学习视觉变化，再用跨领域任务分别学习两种控制，最后用同时标注移动与操作的轨迹学习它们如何相互影响。推理时，AKM 从较早的观测中找回相关画面，补充近期画面缺少的信息。

### 方法如何工作

1. 从通用视频和具身视频学习场景随时间变化的规律，建立生成后续画面的基础。
2. 把整体移动和局部操作分别表示成视觉动作视频，利用不同领域的监督学习各自的效果。
3. 用同时标注两种动作的轨迹训练联合预测，使模型学习视角变化与物体运动之间的关系。
4. 生成后续画面时检索相关历史视图，补回近期观测之外的物体和场景信息。

### 必要术语

- 视觉动作视频：用一段视觉序列表达动作如何展开；便于把不同类型的控制组合起来。
- 三流扩散 Transformer：通过多路信息交互逐步生成预测画面的模型；在本文中学习组合动作的视觉后果。
- AKM：按当前需要找回历史关键帧的记忆模块；用于维持长时间交互中的场景一致性。

## 证据

摘要报告，模型在 WorldOracle 的 Core、Policy、Long，WorldSimProbe 的 RoboTwin T2、T3 和 HTEWorld 对应指标上均居所比较模型首位。WorldOracle 的 5 种设置中，SV Score 领先所列最佳基线 5.53 至 10.53 分。HTEWorld 的 EWMScore 为 64.50，比 WEM（Wan2.2）高 3.02 分。TriWorldBench 官方排名中，三视角一致性 87.68、任务对齐 87.65，均居首。

## 局限

这些结果支持模型在所列生成评测上的表现。要判断模拟器能否可靠地筛选机器人策略，还得看模拟中表现更好的动作在现实中是否也更好。摘要还未给出 AKM 单独贡献了多少。

- **判断**：建议细读动作视频的构造和分阶段训练，尤其适合想弄清异构数据怎样共同训练可控模拟器的读者。

## 研究关联

面对移动与操作联合标注稀缺的情况，可以先利用不同领域的数据分别学习各类动作效果，再把昂贵的联合轨迹集中用于学习两者的相互影响。这一训练顺序值得借鉴。

### 下一步读哪里

先查动作怎样被转换成视频，以及三条信息流各接收什么。再检查移除联合训练或 AKM 后，移动操作和长时间重访场景的指标分别怎样变化。

- **概念**：智能体 Agent 世界模型
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/Pelican-Sim 2.0 A Unified World Model Simulator for Open-World Embodied Interact.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation. We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer. A three-stage training strategy progressively adapts visual dynamics to general and embodied videos, learns factorized controls through cross-domain multi-task supervision, and models their coupled effects using jointly annotated mobile-manipulation trajectories. Our Agentic Keyframe Memory (AKM) module retrieves earlier views of relevant scenes and objects to guide generation beyond the recent observation window. Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65). Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points. We will release our training code and model weights.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28983v1
- Authors: Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding, Yi Zhang, Yuhang Huang, Lingfeng Tan, Junwei Liao, Zebin Huang, Wei Li, Ke Cheng, Han Dong, Yijie Tang, Yong Dai, Jian Tang, Xiaozhu Ju
- Published: 2026-12-17T15:52:42Z
- Age days: 2

</details>
