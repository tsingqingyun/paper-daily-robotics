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
url: "https://arxiv.org/abs/2612.05971v1"
published: "2026-12-03T15:56:28Z"
age_days: 2
score: 40
created: 2026-12-06
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA"]
---

# Next-WAM: Any-to-any World Action Model for Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> Next-WAM 让同一个模型读懂子任务、学习预测未来画面，并输出一段连续动作。训练时用未来图像预测提供监督，执行时用注意力遮罩让动作输出无需等待未来图像生成。

## 问题

操纵策略需要同时弄明白指令要求什么、动作会带来怎样的视觉变化，以及机械臂具体该怎么动。摘要把 VLA 和世界动作模型分别擅长的多模态理解与预测建模视为互补能力，并指出两个方向都难以同时做好三件事。

### 用一个例子理解

理解用例（非论文实验）：输入是“把抽屉拉开”和最近的画面。模型生成“先抓住把手”作为子任务引导，并输出一小段连续动作，把夹爪移向把手并闭合。训练中，预测后续画面可以提供把手及抽屉如何移动的监督，执行这段动作时无需先生成一张抽屉打开的图。

## 创新点或方法

Next-WAM 配置理解、生成和动作三个专家，各自使用独立参数，通过有结构的联合注意力交换信息。模型读取视觉历史，输出用于引导控制的子任务文本，并学习预测未来观测和输出连续动作块。关键改动是遮住动作注意力中通往未来图像潜变量的连接。这样，未来图像预测仍可在训练中监督控制表征，动作分支部署时可以直接输出。摘要未展开完整的注意力连接、各项训练损失或子任务文本的生成频率。

### 方法如何工作

1. 把视觉历史和任务信息送入联合模型，形成可供不同专家使用的当前状态信息。
2. 生成子任务文本引导控制，并在训练中预测未来观测，让表征有机会学到状态如何变化。
3. 遮住动作分支对未来图像潜变量的注意力连接，使部署时可以直接给出连续动作块。

### 必要术语

- 联合注意力：让不同分支在指定连接上读取彼此的信息；本文用它让专家交流，并限制动作分支读取未来图像。
- 未来图像潜变量：未来画面在模型内部的压缩表示；本文遮住动作分支对它的直接访问。
- 动作块：一次输出的一小段连续控制指令；本文用它驱动接下来若干控制步。

## 证据

摘要报告，在未使用额外具身预训练的条件下，Next-WAM 在 LIBERO 和 LIBERO-Plus 仿真基准上分别达到 98.4% 和 72.5% 成功率。相对 Fast-WAM 的提升，摘要分别写为 0.8% 和 21.0%，未注明是百分点还是相对百分比。摘要还报告了根据指令完成操纵的真机实验，未交代任务、成功率和对照。仿真结果支持总体方法在这两个基准上的表现，单独归因于图像预测监督还需要消融。

## 局限

我的待核查项是扩大模型或增加训练目标各自贡献了多少，以及遮罩具体切断了哪些依赖。摘要确认动作推理无需生成未来图像，但实际控制周期是否缩短、缩短多少，仍要看部署耗时。

- **判断**：值得读到联合注意力的连接方式和未来预测的消融，这是判断设计能否迁移到其他控制模型的依据。

## 研究关联

如果未来观测适合给当前状态表征提供训练信号，可以先把它当作辅助目标，再检查控制分支能否脱离该预测的在线输出。这让训练时利用的信息和执行时的计算依赖可以分别设计。

### 下一步读哪里

先查联合注意力允许哪些模态互读，以及未来图像的监督如何传到控制表征。再查去掉图像预测后的基准成绩、Fast-WAM 的对比口径，以及部署计时包含哪些生成步骤。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA
- **筛选分数**：40
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Next-WAM Any-to-any World Action Model for Robotic Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions. In this work, we introduce Next-WAM, an any-to-any World-Action Model that unifies these capabilities within a single multimodal framework. Built upon a Mixture-of-Transformers (MoT) architecture, our model consists of understanding, generation, and action experts with disjoint parameters and structured joint attention. It fuses modality-specific encodings while enabling cross-modal information exchange. Powered by this design, Next-WAM consumes visual history, produces subtask text as control guidance, predicts future observations, and outputs continuous action chunks. Notably, by masking future-image latents from the action attention stream, Next-WAM leverages visual prediction to supervise control representations, without needing to generate future images at action inference time. Trained without extra embodied pretraining, Next-WAM attains 98.4\% success on LIBERO and 72.5\% on LIBERO-Plus, outperforming Fast-WAM by 0.8\% and 21.0\%, respectively. Real-robot experiments further validate Next-WAM's capacity to reason from task instructions for manipulation. Source code and checkpoints will be made public.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05971v1
- Authors: Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang, Ryan Ji, Shuo Jiang, Runwei Guan, Peiwen Sun, Fei Zhou, Chuang Yu, Mingxing Wen, Xiangyu Yue
- Published: 2026-12-03T15:56:28Z
- Age days: 2

</details>
