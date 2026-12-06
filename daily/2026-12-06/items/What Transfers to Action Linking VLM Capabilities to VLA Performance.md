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
url: "https://arxiv.org/abs/2612.05699v1"
published: "2026-12-03T13:43:02Z"
age_days: 2
score: 35
created: 2026-12-06
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# What Transfers to Action: Linking VLM Capabilities to VLA Performance

> [!summary] 这篇论文到底做了什么（基于摘要）
> VLM-VLA 研究视觉语言模型改成机器人策略后，原来的能力还有多少能影响动作。它先看操作相关的视觉语言评分能否预测执行成绩，再替换骨干的内部特征，观察预测动作会不会跟着变。

## 问题

机器人要在不同任务、物体和场景里选动作。用预训练视觉语言模型做骨干，期待它把已学到的知识带进策略，但有两个问题：选骨干时，较高的操作相关评分能否预示机器人更容易完成任务？训练成动作策略后，原来测到的能力是否仍参与动作计算？只看最终成功率，很难回答第二个问题。

### 用一个例子理解

理解用例（非论文实验）：给策略一张杯子在盘子左侧的图和抓杯指令，再把对应内部特征换成从杯子位于右侧的图提取的特征。其余输入保持相同，观察预测抓取方向是否向右偏移。

## 创新点或方法

VLM-VLA-Bench 先测骨干与操作相关的能力。训练阶段，作者用被测模型作骨干训练各自的 VLA 策略。评估阶段，VLM-VLA-Analysis 比较骨干得分与闭环成功率，并把反事实条件下的骨干激活换进动作预测，检查输出是否朝该条件对应的动作偏移。作者还用简单线性映射，检验原模型中与所选能力有关的通道位置，能否预测改造后对动作敏感的通道位置。摘要未说明反事实样本的构造和具体替换层。

### 方法如何工作

1. 先对视觉语言骨干做操作相关测验，得到可与执行表现对照的能力分数。
2. 用各骨干训练动作策略，再测试策略连续观察和行动时能否完成任务，检查两个指标是否同向变化。
3. 在预测时替换反事实激活，用动作偏移判断内部特征是否参与当前决策。
4. 映射适配前后的通道位置，检查原模型中的能力线索能否帮助定位动作敏感通道。

### 必要术语

- 激活替换：把一次前向计算的中间值换成另一个输入产生的值；本文用它干预动作预测。
- 动作敏感通道：内部表征中与动作变化有关的分量；本文尝试用适配前的通道位置预测它们。
- 闭环成功率：策略边观察边行动时，最终完成任务的比例；本文用它衡量实际执行表现。

## 证据

摘要报告，较高的 VLM 得分可以对应较高的闭环成功率，激活替换会让预测动作朝反事实动作偏移，线性映射也能部分预测动作敏感通道的位置。闭环比较回答的是评分与执行成绩是否一起变化，激活干预则支持被替换的特征会影响所测预测。具体任务、仿真或真机条件、骨干名单、相关强度和动作偏移幅度均未在摘要中说明。

## 局限

通道位置只能部分预测。进一步要核查的是，激活替换是否同时带进了别的视觉线索，以及同样的干预会不会改变整段闭环执行的成功率。现有描述支持对动作预测的局部因果判断，骨干得分与闭环成功率的关系仍属于相关性。

- **判断**：值得读到激活替换的实验设计，尤其是替换对象和对照条件，因为它们决定能把动作变化归因到多具体的能力。

## 研究关联

如果要拿预训练模型的评分来选机器人骨干，可以先问评分是否覆盖操作实际需要的能力，再用内部特征干预检查这项能力有没有进入动作计算。这样能把选型依据与机制证据分开看。

### 下一步读哪里

先查基准测了哪些能力、各骨干的动作训练条件是否可比。读到干预时，核对反事实如何配对、替换了哪些激活，以及动作偏移用什么量衡量。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/What Transfers to Action Linking VLM Capabilities to VLA Performance.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM capabilities persist through adaptation to influence action predictions? To answer these questions, we introduce \textbf{VLM-VLA}, a systematic study framework that connects VLM capabilities to downstream VLA performance. It comprises \textbf{VLM-VLA-Bench}, a benchmark for manipulation-relevant VLM capabilities, and \textbf{VLM-VLA-Analysis}, which combines correlation and intervention analyses. We evaluate VLMs' manipulation-relevant capabilities using our benchmark and train VLA policies with these models as backbones. We find that higher VLM scores can correspond to higher closed-loop success rates, suggesting that benchmark performance can help predict downstream VLA performance. To investigate the underlying mechanism, we use activation patching to show that counterfactual backbone features shift VLA action predictions toward their counterfactual counterparts. Moreover, a simple linear map from VLM channel locations associated with the selected capabilities partially predicts the locations of action-sensitive VLA channels. Together, our findings link VLM capabilities to downstream VLA performance and suggest that these capabilities persist through adaptation to shape action predictions.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05699v1
- Authors: Pengyu Yan, Yichen Zhu, Kaixuan Wang, Zecong Tang, Shaojia Xing, Yechi Liu, Haoran Li, Lingyi Meng, Songkai Cheng, Tianjian Gao, Bolin Zhang, Ping Luo, Yu Zhang
- Published: 2026-12-03T13:43:02Z
- Age days: 2

</details>
