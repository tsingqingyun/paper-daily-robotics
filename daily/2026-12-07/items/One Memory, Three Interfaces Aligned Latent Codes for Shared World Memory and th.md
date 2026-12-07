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
url: "https://arxiv.org/abs/2612.05638v1"
published: "2026-12-03T13:04:37Z"
age_days: 3
score: 30
created: 2026-12-07
concepts: ["世界模型", "具身智能评测与基准"]
---

# One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit

> [!summary] 这篇论文到底做了什么（基于摘要）
> BindGram 让生成、语言问答和动作接口读写同一份世界记忆，原有骨干保持冻结。它约束各接口写入的编码彼此对齐，使一个接口更新的状态能被另一个接口正确读出。

## 问题

持续记忆可以让模型保留场景状态，但生成视频、回答问题和选择动作时，各接口往往维护自己的版本。抽屉在生成侧打开后，问答或动作侧的副本可能还停在旧状态。即便多个接口共用骨干或注意力，模型仍可能各存一份状态。这里的具体任务是让写入和读取跨过接口边界。

### 用一个例子理解

理解用例（非论文实验）。输入是生成接口观察到的抽屉打开后的状态。它将这次更新写入共享记忆，语言接口随后读取同一记录并回答抽屉是否打开，动作接口也可读取该状态来选择下一步。这个例子要检验的是，后两个接口能否用上第一个接口写进去的信息。

## 创新点或方法

BindGram 把对齐放在记忆接口上。骨干模型保持冻结，学习与共享潜在记忆对接的表示。写入时约束不同接口对同一状态给出的编码彼此接近，读取时再通过适配器把存储内容交给所需接口。推理时可以由一个接口写入、另一个接口读取。摘要未说明怎样得到相同状态的跨接口训练样本，也未说明连续写入怎样更新已有记录。

### 方法如何工作

1. 用共享编码承载场景状态，使三类接口有同一处可读写的记录。
2. 训练时约束各接口对同一状态的写入编码，使读出的内容尽量少受写入来源影响。
3. 用各接口的适配器读取共享编码，产出所需的生成、答问或动作信息。
4. 交换写入和读取的接口来测迁移，并检查共同编码能否保留各接口所需的信息。

### 必要术语

- 写入对齐残差：不同接口写同一状态时编码还差多少；本文用它约束跨接口读取误差。
- Lipschitz 常数：输入变化最多能把输出放大多少；本文用它描述读取适配器的敏感度。
- 容量干扰：编码容量有限时，保留一个接口所需的信息会挤占另一个接口的空间；本文给出了低于临界预算时的失真限制。

## 证据

摘要报告，在受控合成域里，约束写入后跨接口一致性从随机水平升到 0.94，无约束共享存储为 0.43。摘要未定义一致性的计算方式或随机水平的数值。理论结果给出两个条件：编码预算低于临界值时，任何编码器都无法让三个接口的失真同时为零。跨接口误差上界为适配器的 Lipschitz 常数乘以写入对齐残差，作者称这个界可达到。具身生成、问答和操控基准也有评估，摘要未给出它们的数值或环境类型。

## 局限

作者明确给出了低容量下的失真限制。写入对齐带来的误差保证还取决于读取适配器对编码变化有多敏感。我会核查合成域结果覆盖哪些读写方向，以及连续更新时错误是否会累积。现有数字无法用来估计真实机器人上的操控收益。

- **判断**：值得读合成实验的交叉读写协议和两条定理的假设，尤其要看一致性指标怎样暴露各接口遗漏的信息。

## 研究关联

共享记忆可以用交叉读写来验收。让生成端写入状态，让动作端读取，再交换方向测试。这样可以发现只看各接口自身输出会漏掉的错配。理论结果还提示，当写入已经对齐但多个接口仍各丢一部分信息时，应检查记忆容量。

### 下一步读哪里

先查评测是否逐一报告各个跨接口方向，以及 0.94 的计分标准。随后核查容量定理里的预算和失真怎样定义，误差界怎样度量残差与适配器敏感度。最后看具身基准是否也明确要求一个接口写入、另一个接口读取。

- **概念**：世界模型 具身智能评测与基准
- **筛选分数**：30
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/One Memory, Three Interfaces Aligned Latent Codes for Shared World Memory and th.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test is cross-interface transfer: memory written through one interface must be read correctly through another. Two results delimit when this is possible. A capacity-interference lower bound shows that below a critical code budget no encoder can drive all three interface distortions to zero; interference is moved, never removed. A transfer bound shows that cross-interface error is at most the adapter's Lipschitz constant times the write-alignment residual, and is tight. In a controlled synthetic domain, constraining the write side raises cross-interface consistency from chance to 0.94, while an unconstrained shared store reaches only 0.43. We also evaluate on embodied generation, question answering and manipulation benchmarks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05638v1
- Authors: Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo, Kefu Xu, Congjing Ran, Bin Chong
- Published: 2026-12-03T13:04:37Z
- Age days: 3

</details>
