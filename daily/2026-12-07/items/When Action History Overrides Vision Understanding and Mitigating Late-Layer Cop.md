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
url: "https://arxiv.org/abs/2612.05412v1"
published: "2026-12-03T10:18:03Z"
age_days: 3
score: 31
created: 2026-12-07
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA"]
---

# When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> 《When Action History Overrides Vision》发现，游戏智能体即使仍编码着视觉目标的方向，后层注意力也能让它沿用过时动作。作者用成对的动作历史训练 LoRA，并把反事实损失只加到需要改变的动作通道。

## 问题

三维游戏智能体用近期画面和过去动作来决定下一步。动作历史在短时遮挡下有助于维持运动，但目标消失或镜头转向后，继续出拳或沿旧方向转头就成了错误。难点是让模型在画面突变时放下旧动作，同时保住其他通道里仍然有用的连续控制。

### 用一个例子理解

理解用例（非论文实验）。同一段游戏画面里，物体已从准星前移开，而两份输入历史分别记录连续攻击和未攻击。训练时只检查攻击通道是否应停止，移动通道不吃这项反事实损失。预期输出是松开攻击键，同时仍按眼前画面决定要不要继续移动。

## 创新点或方法

作者先检查后层隐藏状态能否线性读出视觉目标方向，再在相同镜头转动片段上交换少数后层注意力头的输出，观察转向是否被冲突历史带偏。训练时，用成对历史做对照，只对会变化的动作通道施加反事实损失，用 LoRA 更新模型。摘要只说明到此，没交代历史配对如何构造、变化通道怎么标，也未说明部署时是否有额外处理。

### 方法如何工作

1. 从后层隐藏状态读取视觉目标方向，先确认输出出错时模型内部还有没有可用的方向信息。
2. 固定镜头片段，只交换选定注意力头的输出，观察错误是否随干预出现或消失。
3. 用成对历史与局部反事实损失训练 LoRA，再分别看突变时动作是否切对，以及闭环能否完成整个游戏任务。

### 必要术语

- 线性读出：用简单的线性映射从隐藏状态取出信息；本文用它检查目标方向是否仍被编码。
- 注意力头输出交换：把某次运行的头输出替换成另一份历史下的输出；本文用它直接测试这些头对转向的影响。
- 掩码反事实损失：比较替代历史时，只在指定输出维度计入训练损失；本文用它针对需要改变的动作通道。

## 证据

摘要覆盖三个 2B–9B 的 VLA 骨干。对微调后的 OpenHA-7B，在相同镜头片段中换入冲突历史对应的头输出，使 20 次中的 19 次转错方向，反向交换恢复全部 20 次。匹配训练预算下，三个骨干的转换准确率均提高，摘要未给分模型数值。Minecraft 闭环测试中，OpenHA-7B 解出 27 个世界中的 21 个，仅用真实历史训练的对照为 12 个。迁移到 ViZDoom 时，Minecraft 训练的 GameScaling-2B 适配器把对空射击从 51.1% 降到 4.6%，未做 Doom 微调。以上均为摘要结果，场景和动作指标各自独立。

## 局限

摘要的交换实验为特定模型、头和镜头片段提供了因果干预证据。线性读出只表明方向信息仍可提取。我会核查换到其他场景和骨干后，少数注意力头是否仍能解释错误，以及削弱历史依赖会不会伤到遮挡期间本该延续的动作。闭环证据来自游戏环境，真机控制仍待检验。

- **判断**：值得先读头输出交换，再追到训练样本构造和通道掩码，因为它们决定这种定位和修正能否用于其他动作失败。

## 研究关联

模型里读得出某条视觉信息，和这条信息能左右最终动作，是两个问题。若智能体说得出目标变了却仍重复旧动作，可以先固定画面、干预历史相关输出，再决定是否需要重训视觉模块。若冲突集中在一个动作维度，也可以把额外训练信号限制在该维度。

### 下一步读哪里

先核查注意力头是怎样选出的，测试片段是否独立于选头过程。再找成对历史、动作标签和掩码的具体构造，最后检查无冲突和短时遮挡条件下是否保住了原来的控制能力。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：HTTPError: HTTP Error 404: Not Found

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/When Action History Overrides Vision Understanding and Mitigating Late-Layer Cop.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the changing channel. Under matched budgets, transition accuracy improves across all three backbones, and OpenHA-7B solves 21 of 27 closed-loop Minecraft worlds versus 12 for authentic-history training. In ViZDoom, a Minecraft-trained GameScaling-2B adapter cuts empty-air firing from 51.1% to 4.6% without Doom fine-tuning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05412v1
- Authors: Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li, Wei Wang
- Published: 2026-12-03T10:18:03Z
- Age days: 3

</details>
