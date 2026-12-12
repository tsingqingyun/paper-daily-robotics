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
url: "https://arxiv.org/abs/2612.16444v1"
published: "2026-12-10T09:42:20Z"
age_days: 1
score: 32
created: 2026-12-12
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA"]
---

# FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> FocalRoute 让多相机机器人在每轮规划时，把有限的视觉令牌优先花在当前操作需要看清的区域。其余画面仍能通过一组压缩令牌影响动作，给策略保留全局线索。

## 问题

近距离操作要看清槽口或物体边缘，也要掌握其他物体和相机视角里的场景信息。操作阶段一变，有用的区域就可能换到另一台相机。常规 VLA 每轮把各视角的密集视觉令牌都送进主干网络，算力也花在当下用不到的区域。

### 用一个例子理解

理解用例（非论文实验）。机器人用顶视和腕部相机把插头插入插座。接近时，顶视里插座周围的位置关系可能占用较多细节令牌。对准时，细节预算可以转向腕部画面里的插头边沿和插孔，其余画面仍经聚合进入策略，最终输出下一步动作。

## 创新点或方法

FocalRoute 用两条支路处理相同的多视角输入。选择器依据当前观察和指令，在所有视角一起挑选要保留的视觉令牌，细节预算可以随任务转移。聚合器把所有有效视觉令牌汇总成少量令牌，让未被单独选中的区域仍有信息通路。训练时，离线语义标注用于校准选择预算并监督选择器，聚合器从动作预测中学习。推理时，两路输出合用固定视觉预算，每轮按当前画面和指令重新分配。摘要未给出两路的具体配额和聚合实现。

### 方法如何工作

1. 读取多相机观察和指令，为本轮规划确定哪些局部细节最相关。
2. 在所有视角共同筛选令牌，让当前最有用的视角占用更多细节预算。
3. 从全部有效令牌生成少量汇总令牌，保留未被选中区域影响决策的路径。
4. 把选择和汇总得到的令牌交给动作主干，在固定的视觉输入预算内生成动作。

### 必要术语

- 视觉令牌：模型可处理的图像特征单元；本文限制每轮送入动作主干的单元总量。
- 令牌选择：挑出部分已有视觉特征；本文借它保留当前操作需要的局部细节。
- 令牌聚合：把多处视觉信息汇总到较少的特征单元；本文借它保留更广的场景线索。

## 证据

据摘要，接入 FocalRoute 的 π₀.₅ 在 LIBERO 仿真上用 64 和 128 个视觉令牌分别达到 95.60% 和 97.05% 成功率。在 RTX 4090 上，测得端到端推理耗时分别为 15.57 和 16.76 毫秒。未压缩的 512 令牌策略耗时 27.39 毫秒，分别对应 1.76 倍和 1.63 倍加速。延迟收益有同一硬件的基线，摘要未列该基线的成功率，因此无法据此算出压缩造成的成功率变化。

## 局限

给定节选的证据来自 LIBERO 和一张桌面显卡。要判断是否适合真机或边缘部署，需核查选择与聚合本身的耗时，以及任务级结果是否掩盖了遮挡、小目标和操作阶段切换时的退化。

- **判断**：值得读到预算分配消融和完整延迟分解，重点看聚合支路在细节选错时能保住多少成功率。

## 研究关联

多视角压缩可以把两个问题分别处理。一是这一步哪里必须保留原有细节，二是其他地方怎样用低成本继续参与动作预测。目标会在视角间切换时，这比提前规定某台相机永远分到多少令牌更值得检验。

### 下一步读哪里

先查相同令牌数下是否对比了固定分配、仅选择和加入聚合的版本。再查未压缩策略的成功率、逐任务差异，以及端到端计时覆盖哪些视觉处理开销。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/FocalRoute Where to Focus, What to Preserve for Visual Token Compression in Visi.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds. Vision-language-action (VLA) models typically pass dense visual tokens from every view to the policy backbone at each planning step, incurring computation for both task-relevant evidence and redundant regions. We present FocalRoute, a task-conditioned visual routing framework that balances explicit detail with compressed context. A Visual Token Selector branch jointly selects task-relevant visual tokens across views, while a Visual Token Aggregator branch combines all valid visual tokens into a small set of aggregated tokens, retaining a path to information beyond the selected regions. At each planning step, FocalRoute reallocates a fixed visual budget across views based on the current observation and instruction. Offline semantic annotations calibrate the selection budget and supervise the Selector, while the Aggregator learns from action prediction. With 64 and 128 visual tokens, FocalRoute-equipped $π_{0.5}$ achieves 95.60% and 97.05% success on LIBERO, respectively. On an NVIDIA RTX 4090, their measured end-to-end inference latencies are 15.57 and 16.76 ms, compared with 27.39 ms for the uncompressed 512-visual-token policy, yielding $1.76\times$ and $1.63\times$ speedups, respectively.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16444v1
- Authors: Shenli Zheng, Yu Zhong, Jiacheng Yang, Rongyu Zhang, Zhou Fang, Enyu Li, Peiwen Lin, Chuang Wang, Yuan Du, Yijiang Liu, Li Du
- Published: 2026-12-10T09:42:20Z
- Age days: 1

</details>
