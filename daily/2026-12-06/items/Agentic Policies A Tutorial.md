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
url: "https://arxiv.org/abs/2612.06301v1"
published: "2026-12-03T18:58:38Z"
age_days: 2
score: 36
created: 2026-12-06
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Agentic Policies: A Tutorial

> [!summary] 这篇论文到底做了什么（基于摘要）
> 《Agentic Policies》教你把一个现成语言或视觉语言模型接进机器人控制循环。模型每轮决定要看什么或怎么动，接收结果后再决定，无需在该机器人或任务上训练模型。

## 问题

训练通用机器人策略需要大量昂贵的交互数据。即使手头已经有能理解任务描述的模型，也还要解决它怎样读取机器人状态、怎样发出能执行的命令、失败后怎样根据反馈调整。教程讲的是怎样亲手接通这一整条链路。

### 用一个例子理解

理解用例（非论文实验）：给机器人一张桌面图和“把方块推到圆圈里”的指令。模型先调用感知工具查位置，再请求短距离推移。运行时回传新位置后，模型判断要从侧面补推，还是已经可以停下。

## 创新点或方法

把机器人能做的感知和运动封装成工具，用提示词写清任务、接口和规则，再用运行时执行调用、回传结果并继续循环。模型在执行时利用常识和新反馈做决定，教程的基本方案不更新模型参数。作者用最小版 Push-T 代码逐项搭起这些部件，再扩展示例，讨论物理接地、在不重训模型时如何随经验改进，以及黑盒决策的安全问题。

### 方法如何工作

1. 选定现成模型，提供任务描述和可调用工具，使模型能把意图表达成具体请求。
2. 由运行时执行感知或运动请求，把真实返回值送回模型，补上模型看不到的执行状态。
3. 模型根据更新后的状态决定继续观测、修正动作或结束，让决策随执行结果调整。

### 必要术语

- 接入层（harness）：把模型接到机器人上的工具、提示和运行时代码；它决定模型能看到什么、能做什么。
- 闭环：做完一步再看实际结果；在本文中每次反馈都会进入下一轮决策。
- 物理接地：把模型里的物体与动作描述对应到真实状态和约束；它决定工具调用在场景中是否有效。

## 证据

摘要给出的可运行示例是仿真 Push-T，并介绍了可交互尝试的仿真机械臂。提供的材料支持把它当作实现教程。摘要未给成功率、延迟、对比策略或真机结果，因此无法据此估计这种做法比其他策略快多少或稳多少。

## 局限

作者把物理接地、随时间学习和安全列为仍有取舍的问题。我会核查运行时能否拒绝超范围动作，以及工具失败后模型看到的是实际状态还是一条笼统报错。仿真中能跑通循环，离真机部署还有这些接口条件要验证。

- **判断**：值得跟读 Push-T 的最小循环和至少一个失败扩展，读到能指出每次决策由谁发起、执行和验证即可。

## 研究关联

这个拆法适合定位系统卡在哪里。机器人反复推偏时，可以分别检查模型收到的位姿是否足够、运动工具有没有暴露需要的控制方式，以及执行结果是否完整回传。这些问题可以先在接口上验证。

### 下一步读哪里

读代码时追踪一次移动调用的参数、执行结果和下一轮输入。再看失败扩展如何处理过时观测、无效动作和终止条件，以及哪些规则由运行时强制执行。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/Agentic Policies A Tutorial.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision-language model with a harness that the designer builds to connect the model to the robot. The model is never trained on the robot or task. Instead, it uses its common-sense reasoning in a closed loop: it decides what to sense or how to move, observes the result, and decides again. This tutorial guides designers who want to build their own agentic policies. We first formalize an agentic policy and the loop it runs. We then identify what the designer must provide: the model, and a harness made of the tools, the prompt, and the runtime. Each component comes with step-by-step code for a minimal implementation on a simulated Push-T task, listed in the manuscript and provided online in interactive form, so readers can build and test their own agentic policy. We then outline three central challenges for more complex agentic policies: (1) grounding the model in the physical world, (2) learning over time without retraining the model, and (3) improving the safety of these black-box systems. For each challenge we show where the agentic policy falls short, extend our Push-T code, and lay out the design decisions and the tensions that remain unresolved. We conclude with next steps for designers, including an interactive website where they can apply agentic policies to simulated robot arms. The accompanying website is available at https://agenticpolicies.org.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06301v1
- Authors: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey
- Published: 2026-12-03T18:58:38Z
- Age days: 2

</details>
