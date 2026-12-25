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
url: "https://arxiv.org/abs/2509.25681"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 41
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# dVLA: Diffusion Vision-Language-Action Model with Multimodal Chain-of-Thought

> [!summary] 这篇论文到底做了什么（基于摘要）
> dVLA 尝试让机器人在同一个扩散学习过程中同时学会看场景、理解指令和生成动作。它还通过复用推理中的已有计算，缓解扩散模型反复计算带来的延迟。

## 问题

机器人听到一条新指令时，既要认出目标物体，又要理解物体之间的关系，还要把判断变成可以执行的动作。论文关注这些能力能否通过共同训练更好地配合，同时解决扩散推理速度影响部署的问题。摘要没有具体分析已有离散或连续动作策略在哪个环节出错。

### 用一个例子理解

理解用例（非论文实验）：机器人看到料箱里有多个零件，收到“拿出被蓝色盒子挡住的红色零件”的指令。它需要识别遮挡关系，判断先移开盒子，再生成移开和抓取动作。这个例子说明需要协调哪些判断，实际中间表示仍待核查。

## 创新点或方法

扩散模型可以通过逐步去噪生成结果。dVLA 把这一学习方式用于感知、语言理解和动作，并引入多模态思维链，让不同形式的中间推理参与机器人决策。其关键设想是让理解场景的过程与生成动作的过程共享训练目标。推理时加入前缀注意力掩码和 KV 缓存，限制部分信息之间的注意力关系，并复用已经算过的表示。摘要没有交代中间推理具体长什么样、哪些内容参与去噪，以及各种输出按什么顺序生成。

### 方法如何工作

1. 把视觉感知、语言理解和动作纳入同一个扩散训练目标，使这些能力能在训练中共同优化。
2. 加入跨模态的中间推理，尝试把对场景和指令的判断连接到动作生成。中间内容如何组织，摘要只说明到此。
3. 测试时根据场景与指令进行扩散推理，生成机器人要执行的动作。
4. 利用注意力掩码和缓存减少重复计算，降低获得动作所需的等待时间。

### 必要术语

- 扩散模型：通过逐步去除噪声生成结果的模型；本文用其统一训练多种能力。
- 多模态思维链：涉及多种信息形式的中间推理过程；本文借它连接感知、理解和控制。
- 前缀注意力掩码：规定模型计算时哪些位置可以读取哪些信息；本文用于加速推理。
- KV 缓存：保存注意力计算产生的键和值；后续计算可以复用已有结果。

## 证据

据摘要，dVLA 在 LIBERO 仿真基准上的平均成功率为 96.4%，超过参与比较的离散和连续动作策略，作者称达到当时最优。两种推理优化在测试时最多带来约 2 倍加速。真实 Franka 机器人也完成了多类任务，包括需要多步规划的料箱抓取，但摘要没有提供真机成功率、试验次数、基线成绩或绝对推理耗时。

## 局限

仿真总分能说明完整系统表现强，却无法单独证明多模态思维链带来了多少收益。最高加速倍数也无法说明机器人实际多久得到一次动作。我会核查新物体、新指令的独立测试，以及加速前后的成功率变化。

- **判断**：值得深入看统一扩散目标和消融实验，摘要足以说明系统表现，但还不足以复述它最有新意的推理机制。

## 研究关联

一个可以借鉴的研究问题是，给动作模型增加中间的视觉和语言推理监督，是否能减少选错物体、误解关系等错误。验证时可以把目标识别正确率和最终操作成功率分开统计，观察改善发生在哪一步。

### 下一步读哪里

先找一个完整训练样本，确认图像、语言、中间推理和动作各自怎样表示、怎样加噪。再查移除思维链的对照，以及不同去噪步数下的延迟和成功率。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：41
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/dVLA Diffusion Vision-Language-Action Model with Multimodal Chain-of-Thought.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2509.25681v2 Announce Type: replace Abstract: Vision-Language-Action (VLA) models are emerging as a next-generation paradigm for robotics. We introduce dVLA, a diffusion-based VLA that leverages a multimodal chain-of-thought to unify visual perception, language reasoning, and robotic control in a single system. dVLA jointly optimizes perception, language understanding, and action under a single diffusion objective, enabling stronger cross-modal reasoning and better generalization to novel instructions and objects. For practical deployment, we mitigate inference latency by incorporating two acceleration strategies--a prefix attention mask and key-value (KV) caching--yielding up to approximately 2x speedup at test-time inference. We evaluate dVLA in both simulation and the real world: on the LIBERO benchmark it achieves state-of-the-art performance with a 96.4% average success rate, consistently surpassing both discrete and continuous action policies; on a real Franka robot, it succeeds across a diverse task suite, including a challenging bin-picking task that requires multi-step planning, demonstrating robust real-world performance. Together, these results underscore the promise of unified diffusion frameworks for practical, high-performance VLA robotics.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2509.25681
- Authors: Junjie Wen, Minjie Zhu, Jiaming Liu, Zhiyuan Liu, Yicun Yang, Linfeng Zhang, Shanghang Zhang, Yichen Zhu, Yi Xu
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
