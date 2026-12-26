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
url: "https://arxiv.org/abs/2612.40603"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 41
created: 2026-12-26
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# GRAM: Geometric Relational Action Model for Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> GRAM 让机器人分别描述要操作的物体和交互对象的几何特征，再根据两者的空间关系提出候选动作。它想解决一个容易被忽略的问题：即使给了模型几何信息，模型也可能继续凭熟悉的目标画面猜动作。

## 问题

一种常见做法是先预测任务完成后的画面，再从当前画面和目标画面反推动作。作者发现，策略可能利用训练画面里反复出现的视觉线索走捷径，物体换个位置就难以适应。即使额外输入几何信息，原来的视觉捷径仍可能主导决策。困难在于怎样让空间关系实际参与动作生成。

### 用一个例子理解

理解用例（非论文实验）：要求把杯子放到托盘中央。模型分别定位杯子和托盘，发现托盘比杯子更远且偏左，据此提出向左前方移动再放下的动作。若托盘移到右侧，候选动作也应随相对位置改变。

## 创新点或方法

GRAM 保留视觉目标提供的引导，同时给几何信息安排一条明确的使用路径。模型从几何特征出发，分开刻画交互双方与任务有关的形状和位置，再构造双方的关系表示，最后把关系解码成候选动作，用来引导最终动作生成。这样，几何信息可以直接影响动作选择。摘要说明了这条推理路径，但未说明训练时如何监督实体、关系或候选动作，也未交代两类引导怎样合并。

### 方法如何工作

1. 从场景提取几何特征，为判断物体位置和形状提供依据。
2. 分别刻画交互双方与任务相关的几何信息，保留每一方在操作中的角色。
3. 构造双方的空间关系，让动作生成能够利用它们之间的相对位置。
4. 把关系解码成候选动作，再结合视觉引导生成最终动作。摘要未说明具体融合方式。

### 必要术语

- 逆动力学：从当前状态和希望达到的状态反推该做什么动作；这里解释了预测目标画面如何引导操作。
- 捷径学习：模型依赖训练中碰巧好用的线索；本文关注这种依赖怎样妨碍位置变化后的操作。
- 动作提案：供最终决策参考的候选动作；本文用它把几何关系传递给动作生成过程。
- 空间外推：测试位置超出训练时覆盖的范围；用于检查模型能否处理更远或更高等新情况。

## 证据

摘要称 GRAM 在 RoboCasa GR1 Tabletop、其分布外变体及新建的 RoboCasa-Geom 上表现领先。后者控制横向位置、深度和高度，考察范围内插值、范围外外推、新组合和新关系。作者还在真实 IRON 人形机器人上验证了空间推理能力。摘要没有给出具体指标值、基线名称、各类变化下的成绩或真机试验次数，因此只能确认作者报告的表现方向，不能估计优势大小。

## 局限

作者明确指出了视觉目标带来的捷径问题。至于 GRAM 在多大程度上消除了捷径，还要看受控实验能否排除模型容量或额外监督的影响。真机验证的覆盖范围也不能从基准排名推断。

- **判断**：值得优先细读关系如何变成候选动作，以及 RoboCasa-Geom 怎样设计位置变化，这两处最能帮助判断策略到底学会了什么。

## 研究关联

给策略增加深度或三维特征后，如果换位置仍然失败，可以检查模型是否有一步必须把物体间关系转成动作。也可以固定物体外观、只改变相对位置，观察候选动作是否随之改变。

### 下一步读哪里

先查交互实体怎样选取、几何特征来自哪里，再看是否比较了直接加入几何特征与显式构造关系。最后分开看插值、外推和新关系测试，核查哪一类变化真正受益。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：41
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/GRAM Geometric Relational Action Model for Robotic Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.40603v1 Announce Type: cross Abstract: Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40603
- Authors: Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
