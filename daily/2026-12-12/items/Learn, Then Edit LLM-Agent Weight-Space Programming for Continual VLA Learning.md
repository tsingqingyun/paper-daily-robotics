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
url: "https://arxiv.org/abs/2612.16706v1"
published: "2026-12-10T13:03:37Z"
age_days: 1
score: 35
created: 2026-12-12
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA"]
---

# Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning

> [!summary] 这篇论文到底做了什么（基于摘要）
> ALTER 先用 LoRA 让机器人策略学会新任务，再让语言模型代理编写权重编辑程序。程序要做到新任务用得上这份更新，旧任务尽量沿用原来的策略。

## 问题

一个 VLA 已经会按指令操作熟悉物体，现在需要把同一类操作用到新物体上。直接微调确实可能学会新对象，但同一份权重更新也会改变遇到旧对象时的行为。瓶颈是怎样保留已经学到的新行为，同时减少更新对旧技能的干扰。

### 用一个例子理解

理解用例（非论文实验）：原策略会把杯子放到架子上，LoRA 教它把碗放到架子上。执行时，输入是当前画面和指令。若编辑程序能从输入区分碗和杯子，它就可以在处理碗时允许更新起作用，在处理杯子时抑制更新，最后由策略输出当前动作。

## 创新点或方法

ALTER 把学技能和处理干扰分开。第一阶段照常用梯度训练 LoRA，把新技能写进低秩权重更新。第二阶段，GPT-6 Astra 在固定的闭环练习预算内用七种工具读写权重，编出一段无需梯度的短程序。程序的作用是让更新在新任务输入上生效，在旧任务输入上受抑制。评测时使用定稿程序。摘要没有交代它具体读取哪些输入信号、编辑哪些层，以及怎样处理新旧任务难以区分的输入。

### 方法如何工作

1. 用梯度训练 LoRA，先得到一份足以改善新任务表现的权重更新。
2. 让代理用工具检查和编辑权重，并在固定预算内做闭环练习，观察候选编辑对实际执行的影响。
3. 定稿一个控制低秩更新生效范围的程序，让新任务保留增量能力，同时减少旧任务受到的干扰。
4. 把程序固定下来，分别测新旧任务成功率，检查保住旧技能是否以牺牲新技能为代价。

### 必要术语

- LoRA：通过一份低秩增量来微调模型；本文把新技能先学进这份增量。
- 权重空间编程：用程序直接操作模型权重或权重更新；本文用来控制增量何时起作用。
- 闭环练习：每做一个动作，就根据环境返回的新观测继续行动；本文用这种执行过程检验候选编辑。

## 证据

摘要报告，在 π₀.₅ 的 LIBERO-PRO 换物体任务上，LoRA 把新任务成功率从 20.0% 提到 73.7%，旧任务则从 97.5% 降到 26.0%。四次独立代理会话各少于一小时，编辑使遗忘减少 88%–94%。与 EWC、O-LoRA、InfLoRA 风格的训练相比，固定程序在新任务成功率相近时多保留 30–58 个百分点的旧任务成功率。结果跨任务、随机种子和一个两任务序列成立，证据范围是所报告的仿真任务。

## 局限

摘要给出的序列证据限于两项任务。更长序列里多个编辑能否共存，以及外观相近或任务混合的输入会不会触发错误更新，仍待核查。闭环练习结果来自所报仿真设置，真机上的识别和控制误差需要单独验证。

- **判断**：值得读到编辑程序和对照设置，尤其要搞清程序凭什么判断何时该压制更新。

## 研究关联

当某次增量训练已经把新技能学到手，可以先检查旧行为的退化是否来自更新在错误输入上生效。如果新旧情境有可稳定识别的信号，控制更新的使用范围就成了一个可以单独检验的问题。

### 下一步读哪里

先查编辑程序能访问哪些输入或任务标识，再查练习轨迹和最终评测如何划分、遗忘减少比例怎样计算。最后看两任务序列中，后一次编辑是否需要重新处理先前编辑。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/Learn, Then Edit LLM-Agent Weight-Space Programming for Continual VLA Learning.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have. We present, to the best of our knowledge, the first study of weight-space programming (WSP) for continual learning of VLA manipulation policies, in which a language-model agent reads and edits network weights directly. In our learn-then-edit method, ALTER (Agent-Led Tuning-free Editing for Robots), gradient-based LoRA fine-tuning learns the new task; an LLM agent, GPT-6 Astra, then writes a short, gradient-free program that keeps the low-rank update active on new-task inputs and suppresses it on old-task inputs, using seven tools and a fixed budget of closed-loop practice rollouts. On $π_{0.5}$ with LIBERO-PRO tasks that swap the objects of a known instruction, LoRA raises new-task success from 20.0% to 73.7% but lowers old-task success from 97.5% to 26.0%. In four independent agent sessions of under one hour each, editing cuts this forgetting by 88-94%. Fixed editing programs retain 30-58 points more old-task success than EWC-, O-LoRA- and InfLoRA-style training at comparable new-task success, and the effect holds across tasks, seeds and a two-task sequence.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16706v1
- Authors: Zirui Li, Zhiqi Mao, Dongming Wu, Qihang Huang, Yangang Ren, Boyu Ma, Ziwei Liu, Chen Lv
- Published: 2026-12-10T13:03:37Z
- Age days: 1

</details>
