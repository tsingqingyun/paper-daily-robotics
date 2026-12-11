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
url: "https://arxiv.org/abs/2612.14886"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 37
created: 2026-12-11
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# PRESAGE: Predictive RErouting for Safe Action GEneration

> [!summary] 这篇论文到底做了什么（基于摘要）
> PRESAGE 给冻结的动作策略加一层避碰机制，根据障碍物的预测运动改走轨迹。它保护整条机械臂和手里拿着的物体，可以在动作生成时引导，也可以在执行时修正。

## 问题

从示范学来的生成式策略能给出搬运等操作轨迹，但训练时没遇到的障碍物可能突然进入路径。即使夹爪有足够空间，手肘或抓着的物体也可能碰撞。摘要指出，约束只检查末端执行器会漏掉这些部位，沿原计划减速或制动也无法提供绕行路线。

### 用一个例子理解

理解用例（非论文实验）。输入是机器人搬运托盘的原计划和障碍物接下来可能横穿的位置。夹爪本来能通过，机械臂肘部或托盘角却可能与这段预测路径重叠。安全层把这些部位一起纳入约束，输出一段能继续搬运且留出避让空间的调整动作。

## 创新点或方法

PRESAGE 用同一套控制屏障函数规范约束整臂和被携物与移动障碍物的相对运动。它可以在生成阶段用软引导影响候选轨迹，也可以执行时用模型预测控制过滤即将执行的动作，还可以两阶段一起用。原策略保持冻结，安全层无需训练。摘要未说明障碍物预测怎样得到、预测失准时如何处理，也未给出软引导与执行过滤各自的保证条件。

### 方法如何工作

1. 让冻结策略给出操作动作或轨迹，保留它从示范学到的任务行为。
2. 用障碍物的预测运动评估整臂和被携物的碰撞约束，找出原计划中需要调整的部分。
3. 在生成阶段引导轨迹，或在执行阶段用预测控制过滤动作，也可合用两者，使受约束的部位随轨迹绕行。

### 必要术语

- 控制屏障函数：用数学条件描述系统怎样留在安全区域；在本文中为整臂与被携物提供统一避碰约束。
- 模型预测控制：根据当前状态预测短期后果，并据此挑选要执行的控制；在本文中用来过滤原策略动作。
- 安全成功率：完成任务且满足安全判据的回合比例；在本文中用来衡量避碰后任务还能完成多少。

## 证据

摘要报告，评估覆盖扩散和流匹配策略、两项操作任务、四种仿真机械臂和一台真机。在带移动人臂模型的抓放任务中，执行过滤把 Diffusion Policy 的安全成功率从 20.5% 提到 61.5%，并报告零碰撞。在采用论文所用生成器的比较中，基线最高不超过 32.7%。摘要未把该组数字单独归到真机或仿真。在两个 VLA 基准上，冻结策略的两个检查点碰撞率下降，摘要未给降幅。

## 局限

论文所报零碰撞针对该组测试。共享空间中的表现还取决于障碍物运动预测、控制延迟和机械臂可用的绕行空间。我会查真机的试验次数、零碰撞结果所对应的环境，以及安全层找不到可行轨迹时系统如何行动。

- **判断**：值得读到整臂约束和执行过滤的实现，特别是预测偏差下的处理方式。这决定冻结策略加装安全层的结果能迁移到哪些设备和场景。

## 研究关联

若原策略已经会做任务，可以保留它给出的动作意图，把改道交给掌握当前障碍物运动的模块。这个办法适合拿来检查一类具体问题：末端轨迹虽可行，整臂和被搬运物体的扫掠空间是否也留得出绕行余量。

### 下一步读哪里

先查约束如何覆盖各臂段和被携物，以及障碍物预测如何进入生成引导与执行过滤。看结果时分别核对仿真、真机和 VLA 基准的碰撞率、任务完成率与安全成功率，再看各施加阶段是否有独立对照。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：37
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/PRESAGE Predictive RErouting for Safe Action GEneration.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.14886v1 Announce Type: new Abstract: From diffusion planners to vision-language-action models, generative motion policies learn complex manipulation from demonstrations. However, they have no mechanism to avoid collisions with a previously unseen or moving obstacle. We present PRESAGE, a training-free safety layer that uses a single control barrier function specification to protect the whole arm of a robot under a frozen generative policy against collisions. The specification is enforced as soft guidance at generation time, as a model predictive control filter at execution time, or as both. The layer reroutes every arm link and the carried object around the obstacle, using its predicted motion, instead of restricting the constraint to the end effector or braking along the motion plan. The layer is generator-agnostic and embodiment-agnostic by construction. We evaluate it on diffusion and flow-matching policies, across two manipulation tasks, four simulated robot arms and a real robot, with a human arm model as the moving obstacle. In the pick-and-place task with a moving human arm, the filter raises the safe success rate of Diffusion Policy from 20.5% to 61.5% with no collision, while no baseline exceeds 32.7% with our generators. Furthermore, we evaluate it on two vision-language-action benchmarks, where it lowers the collision rate of two checkpoints of a frozen policy without retraining. To the best of our knowledge this is the first training-free safety layer that reroutes the whole arm of a robot under a frozen generative policy around a moving obstacle, as is common in shared human-robot workspaces.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.14886
- Authors: Gabriel Peixoto de Carvalho, Fernanda Miyuki Yamada, Hiroki Takahashi, Tetsuya Sawanobori, Takato Horii
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
