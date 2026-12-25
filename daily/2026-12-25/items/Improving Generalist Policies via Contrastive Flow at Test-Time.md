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
url: "https://arxiv.org/abs/2612.27445"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-25
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Improving Generalist Policies via Contrastive Flow at Test-Time

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人可能已经看准了目标，手却仍然伸向训练时常见的位置。ContrastFlow 在生成动作时临时遮住模型关注的区域，比较遮挡前后的预测，再放大目标画面对动作的影响，全程不用重新训练。

## 问题

通用策略在新场景里容易沿用训练中常见的动作。作者观察到一个值得拆开的现象，模型处理指令时，注意力已经落在与动作有关的画面区域，可最终动作仍然没有充分随这些区域变化。单看注意力图，很容易高估模型利用视觉信息的程度。

### 用一个例子理解

理解用例（非论文实验）指令是拿起红杯，杯子今天摆在桌面右侧。完整画面下，策略略向右伸手，遮住红杯区域后，策略更倾向伸向桌面中央。ContrastFlow 放大两份预测之间向右的差异，最终生成更偏右的抓取计划。

## 创新点或方法

通常，策略根据当前观测逐步生成动作。ContrastFlow 让同一个策略额外回答一个问题，如果看不到它最关注的那部分画面，动作会往哪个方向变化？它遮住相应的视觉单元，得到一份对照预测。生成动作的每一步都可以比较完整画面与遮挡画面下的更新方向，并强化两者的差异。这样，只有看到目标区域才会出现的动作调整，就有机会在最终计划里占更大比重。整个改动发生在推理阶段，无需辅助模型或新增训练。

### 方法如何工作

1. 根据指令查看模型关注的视觉单元，选出可能影响本次动作的区域。
2. 保留完整观测得到正常预测，再遮住选定区域，让同一策略提供缺少这些线索时的预测。
3. 比较两份预测的更新方向，找出动作生成对这部分画面的响应。
4. 在逐步生成动作时放大这份差异，使最终动作计划更受当前观测影响。

### 必要术语

- 文本到视觉注意力：模型处理文字时给不同图像区域分配的权重；本文据此选择要遮住的区域。
- 视觉单元（token）：模型内部表示局部画面的一组特征；遮住它们可以构造缺少部分视觉信息的对照。
- 流积分：沿模型预测的更新方向逐步生成动作计划；本文在这个过程中调整方向，这里的速度指生成过程中的变化率，并非机械臂实际移动速度。

## 证据

摘要报告，在 LIBERO-PRO 的分布外测试和 RoboLab 的 120 项仿真任务上，π₀.₅ 与 Cosmos3 均有改善。四项真机精细操作测试覆盖五个模型、三种架构，作者也报告了改善。分析显示动作计划更靠近目标，方差约减半。摘要没有列出各模型的成功率增幅、方差的具体计算方式或推理耗时，因此还无法判断哪类任务收益最大。

## 局限

遮住一块画面可能同时去掉目标和周围的空间线索，预测差异未必全部来自目标本身。我会核查随机遮挡、错误区域遮挡的对照，以及注意力选错位置时，放大差异是否反而让动作偏得更远。

- **判断**：值得精读推理公式与遮挡对照实验，最可借鉴的是用模型自身构造对照，直接检验视觉信息如何影响动作。

## 研究关联

诊断视觉策略时，可以同时检查模型关注哪里，以及拿掉那部分信息后动作改变了多少。两者如果明显脱节，就值得先试推理阶段的干预，尤其是在策略权重无法更新时。

### 下一步读哪里

先看如何从注意力选出遮挡区域，再查差异放大的强度和介入哪些生成步骤。读实验时把目标偏差、动作方差、任务成功率和实际延迟放在一起看，确认动作更集中时是否也更准确。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Improving Generalist Policies via Contrastive Flow at Test-Time.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.27445v2 Announce Type: replace Abstract: Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet the generated actions remain under-conditioned on those regions. To ground the actions in these regions, we propose ContrastFlow, a test-time method that needs no additional training and no auxiliary models. ContrastFlow masks the attended visual tokens to obtain a negative reference from the policy itself, and amplifies the contrast between the velocity predictions with and without those tokens during flow integration. We show that ContrastFlow substantially improves the vision-language-action model $\pi_{0.5}$ and the world action model Cosmos3 on the out-of-distribution tests of LIBERO-PRO and the 120 tasks of RoboLab in simulation. In real-world evaluations across four fine-grained manipulation tasks, our method improves the performance of five models ($\pi_{0.5}$, MolmoAct2, Anchor-Align, Cosmos3-Edge, and Qwen-GR00T) spanning three architectures while incurring minimal inference overhead. We further show, through a detailed analysis, that ContrastFlow shifts action plans toward the target and reduces their variance by about half. Project Page: contrastflow.github.io

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.27445
- Authors: Dwip Dalal, Chahit Jain, Aditya Potnis, Paul Pamichev, Yanlin Chen, Svetlana Lazebnik, Unnat Jain
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
