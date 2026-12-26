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
url: "https://arxiv.org/abs/2612.40796"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 40
created: 2026-12-26
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# ORIGIN-0: Embracing Action-Centric Physical AI Pretraining

> [!summary] 这篇论文到底做了什么（基于摘要）
> ORIGIN-0 用 RAW 学习让模型预测交互接下来会变成什么内部状态，同时只把动作解码成实际输出，省去生成未来画面的步骤。它尝试用同一个训练目标学习感知、环境变化和控制。

## 问题

驾驶、导航和机械臂操作都需要理解环境怎样随动作变化，但传感器、动作维度和控制时长各不相同。现有路线分别强调从观测生成动作、联合建模世界与动作，或给定动作预测世界。作者追问，能否找到一个共同的学习目标，让这些不同来源的交互数据一起用于预训练。摘要没有证明某条现有路线普遍失效。

### 用一个例子理解

理解用例（非论文实验）：机械臂把抽屉拉开。模型读入连续观测和交互历史，预测接下来抽屉与手爪状态的内部表示，并输出一段拉动动作。它无需先画出抽屉打开后的完整图像。

## 创新点或方法

作者把预测对象放在模型内部的特征空间。训练时，模型利用物理交互序列学习预测下一时刻的内部表示，并把动作解码出来，无需还原未来画面的每个像素。这套做法称为 RAW。配套的 World Transformer（WoT）联合处理空间、时间和动作，融合不同传感器的内部表示，并支持维度不同、长度可变的动作序列。执行时输出动作，摘要未说明是否需要反复预测未来状态来规划，也未交代下游适配流程。

### 方法如何工作

1. 把不同传感器的交互序列编码成内部表示，使模型能共同处理空间变化和时间顺序。
2. 训练模型预测下一时刻的表示，利用真实序列后续内容提供学习信号。
3. 从内部表示解码动作，让预测环境变化所学到的信息有机会服务于控制。
4. 面向不同设备生成相应维度和长度的动作序列。摘要未说明部署时怎样决定每段动作的长度。

### 必要术语

- 潜在表示：模型内部用来概括观测的特征；RAW 把它作为预测未来的目标。
- RAW：把表征学习、动作学习和环境变化预测放在一起的训练思路；本文用它组织多领域预训练。
- 动作块：连续一段时间的动作指令；WoT 支持为不同设备生成长度和维度不同的动作块。
- 知识蒸馏：让模型模仿另一个模型提供的学习目标；作者强调 ORIGIN-0 从头训练时没有使用这种方式。

## 证据

摘要报告，ORIGIN-0 约有 10 亿参数，使用 28,000 小时的驾驶、操作、导航及第一视角数据，从头开始单阶段训练，未使用知识蒸馏。作者称它在自动驾驶和具身任务的多领域基准上达到前沿水平，但未列出基准名称、对比模型、指标、成绩或真机与仿真划分。现有材料能说明训练规模和覆盖领域，无法量化跨领域迁移收益。

## 局限

多领域数据共同训练后在多个领域表现好，仍不足以证明领域之间互相帮助。我会重点核查同等训练预算下的单领域对照，以及去掉未来状态预测后动作表现会怎样变化。

- **判断**：建议先读训练目标和跨领域消融，再决定是否深挖 WoT。摘要给出了清楚的研究方向，性能主张还缺可比较的数字。

## 研究关联

如果最终需要的是控制指令，可以先问预测未来时必须保留哪些信息。把预测目标设成内部状态，有机会把像素重建的负担拿掉。关键检验是，这些状态能否保留接触变化、距离和运动趋势等影响决策的细节。

### 下一步读哪里

先核查下一时刻的目标表示怎样产生、如何避免模型总预测相同特征，再看动作学习与状态预测怎样配合。随后查不同设备的动作单位、采样频率和序列长度如何统一，以及迁移时用了多少额外训练。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/ORIGIN-0 Embracing Action-Centric Physical AI Pretraining.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.40796v1 Announce Type: cross Abstract: While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for physical intelligence, i.e., action-centric learning. Through self-supervised next-latent prediction over physical interaction sequences while decoding actions alone without pixel generation, a self-contained objective unifies representation learning, world modeling, and policy pretraining in latent space---a paradigm we term Representation-Action-World (RAW) learning. Realizing this principle demands a physics-native architecture beyond the abstractions of Digital AI. We introduce World Transformer (WoT), a space-time-action backbone featuring native 4D modeling across arbitrary sensors, ViT-free multimodal latent fusion towards scalable encoding, and arbitrary-dimensional, variable-length action chunk generation for heterogeneous embodiments. Together, they give rise to ORIGIN-0, the first physics-native foundation model pretrained in a truly end-to-end regime---entirely from scratch, without knowledge distillation, and in a single stage---powered by a universal data engine unifying 28,000 hours of driving, manipulation, navigation, and egocentric data. At a compact 1B-parameter scale, ORIGIN-0 transfers seamlessly across autonomous driving and embodied applications. To our knowledge, it is the first end-to-end Joint-Embedding Predictive Architecture (JEPA) to achieve frontier performance on non-toy, multi-domain Physical AI benchmarks, establishing a shared foundation across diverse tasks and embodiments.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40796
- Authors: Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, Yiming Wan, Bin Zhang, Ruixiang Sun, Yi Sun, Kai Liang, Ruoyu Chen, Hua Hu, Xingtai Gui, Chuangrong Chen, Jianming Li, Hao Sun, Haokun Wang, Linjunhao Xiao, Lu Zhang, Wei Zhang, Zhaoyuan Zou, Zichao Guo, Peiliang Li, Xiaozhi Chen
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
