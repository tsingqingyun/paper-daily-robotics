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
url: "https://arxiv.org/abs/2607.13429"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-26
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Generalizable VLA Finetuning via Representation Anchoring and Language-Action Alignment

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人跟着示范学动作，学着学着可能把原来认识物体、理解指令的能力丢了。Anchor-Align 一边让微调后的模型保留原有视觉语言表征，一边让它用语言说清当前应该往哪个方向动。

## 问题

把预训练视觉语言模型改造成机器人控制策略，常见做法是给它看相机画面和指令，让它模仿示范动作。麻烦在于，训练只奖励动作预测准确，原来能帮助识别陌生物体和理解语义的内部表征会逐渐改变。混入互联网图文数据可以继续练习语言能力，但这些图文任务与当前机器人动作缺少直接联系，两个训练目标可能互相干扰。

### 用一个例子理解

理解用例（非论文实验）：相机看到桌上一个陌生款式的蓝杯，指令是把杯子移到右侧托盘。训练时，冻结模型提供识别杯子和托盘的表征参照，示范动作提供向右的方向标签及具体位移。部署时，希望策略看到新杯子也能输出合适的移动动作。

## 创新点或方法

Anchor-Align 保留原来的动作模仿训练，额外做两件事。第一，留一份冻结的预训练模型作为参照，让正在微调的模型逐层学习它的内部表征，限制变化幅度，同时允许模型适应控制任务。第二，从示范动作本身提取离散的运动方向标签，让模型针对同一份机器人观察，同时学习语言预测和动作预测。这样，语言训练也在帮助判断下一步该怎么动。两项约束都用于训练，摘要未说明推理时是否还需输出方向词或运行参照模型。

### 方法如何工作

1. 把机器人观察交给冻结的预训练模型，取得各层表征，作为微调期间的参照。
2. 让可训练模型处理同一观察，约束对应层的表征偏移，减少动作训练对已有知识的干扰。
3. 把示范中的连续动作转换为离散方向标签，使语言预测有与当前动作直接相关的学习目标。
4. 联合训练动作预测、方向语言预测和表征蒸馏，让模型既学会具体控制，又保留原有感知能力。

### 必要术语

- 行为克隆（BC）：用示范中的动作作为正确答案；本文以它作为基础训练方式和比较基线。
- 表征蒸馏：让一个模型学习另一个模型的内部特征；本文用冻结模型约束微调造成的变化。
- 动作头：把模型内部特征转换成机器人动作的部分；本文检验了两种不同动作生成方式下的效果。

## 证据

摘要报告了八种真机操作设置，涵盖单臂 xArm7、双臂 YAM，以及分别使用回归和流匹配动作头的两种 VLA 架构。面对新目标、新布局和对运动方向敏感的双臂协作任务，Anchor-Align 均优于普通行为克隆。仿真中，LIBERO-PRO、LIBERO-Plus 和 CALVIN 分别支持其在分布外扰动、感知鲁棒性和长时程控制上的改善。摘要未给出成功率、提升幅度及两个训练目标各自的贡献。

## 局限

逐层表征更接近原模型，是否就是陌生目标表现改善的原因，仍需看消融和表征分析。方向标签也可能丢掉速度、距离和接触力度等信息，需核查哪些任务从中获益最多。

- **判断**：值得精读训练目标和消融实验，尤其要弄清保留旧知识与学习运动方向分别解决了哪类失败。

## 研究关联

值得借鉴的是辅助任务的设计。已有连续动作标签时，可以从中提取更容易用语言表达的粗粒度信息，让语言监督和控制监督共享同一个判断依据。这样尤其适合需要保留预训练语义能力、又缺少额外图文标注的场景。

### 下一步读哪里

先查哪些层参与蒸馏、约束权重如何设定，再看双臂运动如何转换为方向标签。重点找普通行为克隆、单独加入两项目标及同时加入两项的对照，并分别看陌生物体和双臂协作结果。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/Generalizable VLA Finetuning via Representation Anchoring and Language-Action Al.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2607.13429v4 Announce Type: replace-cross Abstract: Finetuning a pretrained vision-language model (VLM) on robot demonstrations via behavior cloning (BC) has become the standard recipe for vision-language-action (VLA) policies. However, BC finetuning progressively overwrites the pretrained representations that support visual and semantic generalization. Co-training on web image-text data, a common remedy, can introduce task interference during finetuning, as its auxiliary language objectives are not directly tied to the actions being learned. We propose Anchor-Align, which augments BC with two objectives: Vision-Language Anchoring distills layer-wise representations from a frozen VLM copy to constrain this drift while allowing action adaptation, and Language-Action Alignment converts each action target into a discrete motion-direction label and jointly trains language and action prediction on the same robot observation. We conduct real-world evaluations across eight manipulation settings on single-arm xArm7 and bimanual YAM robots, using two VLA architectures with regression and flow-matching action heads. Across these settings, Anchor-Align consistently improves over BC on novel targets, layouts, and motion-sensitive bimanual tasks requiring coordinated control. At scale in simulation, we demonstrate consistent improvements on OOD perturbations, perceptual robustness, and long-horizon control across LIBERO-PRO, LIBERO-Plus, and CALVIN, respectively, suggesting that preserving pretrained representations and effective action learning are not fundamentally at odds. Project page: anchoralignvla.github.io

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2607.13429
- Authors: Dwip Dalal, Shivansh Patel, Chahit Jain, Jeonghwan Kim, Utkarsh Mishra, Yuchen Song, Alex Baratian, Hyeonjeong Ha, Heng Ji, Svetlana Lazebnik, Unnat Jain
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
