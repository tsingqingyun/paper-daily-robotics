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
url: "https://arxiv.org/abs/2612.01678"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 34
created: 2026-12-25
concepts: ["智能体 Agent", "机器人学习", "Sim2Real", "具身智能评测与基准"]
---

# LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> LocoMan 把人形机器人走到位、调整姿势、动手操作的过程放进同一套示范和测试里。它还专门测试上层策略与底层控制器能否配合，帮助定位机器人为什么会在连续动作中失败。

## 问题

人形机器人搬东西时，脚站在哪里会决定手够不够得着，拿起东西后的姿势又会影响下一步怎么走。现有数据对这类协同行为覆盖有限，有的测试任务范围也很窄。即使分别测出机器人会走、会抓，也很难据此判断它能否连贯地完成搬运。

### 用一个例子理解

理解用例（非论文实验）：输入目标是把低架上的箱子搬到旁边桌上。机器人先挪脚靠近、屈膝抓箱，再调整姿势起身转向，最后把箱子放稳。查看执行记录时，可以区分它是起初站得太远，还是抱箱转身时失去稳定。

## 创新点或方法

LocoMan 把需要主动动用下肢、协调操作和连续执行的任务纳入采集范围，让人通过沉浸式全身遥操作提供示范。再通过混合渲染和随机改变环境外观，为动作数据补充多样的视觉观察。训练时可以用这些示范学习策略，执行时则要让策略和控制器共同驱动机器人。摘要没有规定统一的训练算法，也没说明各策略在运行时具体输出什么。

### 方法如何工作

1. 按所需能力选择任务，让示范包含走位、姿势调整与手部操作之间的依赖。
2. 由人遥操作机器人完成整段任务，记录连续动作，保留前一步怎样影响下一步的信息。
3. 在多种场景下渲染视觉观察并随机改变外观，使学习策略时能接触更多视觉条件。
4. 让受测策略与控制器配合执行，再分别检查已知任务、真机对应任务和未见组合上的表现。

### 必要术语

- 全身移动操作：机器人一边移动或调整姿势，一边完成手上任务；这里重点考查两者能否协调。
- 高低层策略集成：上层给出动作要求，底层负责落实到身体运动；两者能否配合是单独的测试内容。
- 零样本仿真到真机迁移：在对应真机任务上不先做针对性训练就直接执行；这里用来检验仿真学到的行为能否落地。

## 证据

据摘要，数据覆盖 6 类能力、121 项任务、301 个物体，共 14,510 条示范、42.37 小时动作，渲染涉及 384 个三维高斯泼溅场景。作者测试了代表性策略的能力、高低层配合、仿真到真机迁移和未见任务表现。部分仿真与实物相对应的任务实现了零样本真机迁移，面对新物体和新目标组合时仅取得有限成功。摘要未给出策略名单、各项成功率和真机试验次数，无法比较不同方案的可靠性。

## 局限

作者明确指出，全身协调、长流程执行和策略与控制器的兼容性仍有困难。我会核查真机任务覆盖了哪些下肢动作，以及仿真与实物布置有多接近，这决定了迁移结果能外推多远。

- **判断**：值得细读任务设计和高低层组合测试，尤其适合用来检查自己的评测有没有把全身协调拆得过于简单。

## 研究关联

如果两套策略的任务成功率差得很远，值得固定上层策略、替换底层控制器再测一次。这样有机会看出差距有多少来自控制器能否执行上层给出的动作要求。

### 下一步读哪里

先看任务怎样要求下肢主动参与，再核查高低层配对实验是否控制了其他变量。最后对照真机任务与未见任务的定义，确认分别改变了物体、目标还是环境。

- **概念**：智能体 Agent 机器人学习 Sim2Real 具身智能评测与基准
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/LocoMan A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipul.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.01678v3 Announce Type: replace Abstract: Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid capabilities. We introduce LocoMan, a large-scale dataset and benchmark comprising 121 tasks across six capability categories, emphasizing active lower-body engagement, coordinated manipulation, and long-horizon execution. With immersive whole-body teleoperation, we collect 14,510 human demonstration trajectories involving 301 objects and totaling 42.37 hours of motion. LocoMan is further enriched with diverse visual observations through hybrid rendering across 384 3D Gaussian Splatting scenes and domain randomization. We systematically design and benchmark four downstream evaluation tasks: humanoid policy capability assessment, high- and low-level policy integration, sim-to-real transfer, and unseen-task generalization. Extensive evaluation on representative policies reveals persistent challenges for whole-body coordination, long-horizon execution, and policy-controller compatibility. Real-world evaluation on established corresponding simulated and physical tasks demonstrates zero-shot sim-to-real transfer. The evaluated policies also achieve modest success on unseen tasks involving novel objects and goal combinations. Our benchmark and dataset provide a unified resource for learning whole-body skills and systematically assessing humanoid capabilities and generalization.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.01678
- Authors: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
