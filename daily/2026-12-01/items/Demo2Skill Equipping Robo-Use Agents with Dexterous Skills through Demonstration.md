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
url: "https://arxiv.org/abs/2611.39453v1"
published: "2026-11-29T08:36:56Z"
age_days: 1
score: 36
created: 2026-12-01
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "Sim2Real"]
---

# Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> Demo2Skill 把第一人称人类视频变成机器人可执行、可调用的操作技能。它先重建可交互的场景，再把人手动作转成机器人动作，用仿真试出能保住任务目标的接触方式。

## 问题

视频能示范人如何抓住、推动或转动物体，却难以直接提供机器人所需的接触条件和控制命令。重建画面外观以后，还得确认物体在接触中如何运动。即使看清了人手轨迹，机器人手的形态和运动能力也可能要求另一种抓法。从头学习这些灵巧操作成本较高，作者希望把视频提供的操作线索保留下来。

### 用一个例子理解

理解用例（非论文实验）：输入一段人拧旋钮的视频。先在仿真中重建旋钮及其转轴，再把手指贴住旋钮并转动的动作改成机器人可达的接触轨迹，试出能转到目标位置的版本。输出是一段可调用的旋转技能，也可用它为不同尺寸的旋钮生成示范。

## 创新点或方法

Demo2Skill 先用智能体生成代码，把视频对应的场景写成可调整的模型。多视角比较用于修正几何，MuJoCo 测试用于检查和改进交互行为，验证过的建模过程可以保留。然后按操作目标组织人手动作，映射到机器人并在仿真中修正接触。成功程序既可作为技能调用，也可适配到其他物体几何，筛出的成功轨迹再用于训练 VLA。训练发生在这条数据生成路径上。部署涵盖程序直接迁移和所学策略迁移，摘要未交代两条路径的闭环实现。

### 方法如何工作

1. 从视频生成参数化场景代码，使物体和可交互部件能进入仿真。
2. 用多视角观察检查外形与位置，再用仿真测试交互行为，使场景能承担接触轨迹试验。
3. 按任务目标组织人手动作并映射到机器人，在仿真里修正接触，使轨迹既可执行又能完成操作。
4. 把通过验证的程序保留为技能，并在变化后的物体几何上运行，将成功轨迹用于训练 VLA。

### 必要术语

- 参数化场景：用可修改的参数描述物体和交互关系；本文借此修正场景并生成几何变体。
- 跨本体动作迁移：在人手与机器人结构不同的情况下重建可执行动作；本文用它保留人类示范的操作目标。
- Real-to-sim-to-real：把真实示范引入仿真，再把验证过的操作带回实体机器人；本文用它衔接视频、轨迹和部署。

## 证据

摘要报告重建和任务执行有所改善，并展示了程序直接迁移到实体机器人、仿真训练策略的迁移，以及具身智能体复用技能。直接真机执行与策略迁移是摘要分别报告的结果。摘要未列出任务清单、机器人配置、对照方法、重建误差、成功率或试验次数，因此无法估计各环节带来的增益及真机测试覆盖范围。

## 局限

我会核查视频能在多大程度上约束质量、摩擦等动力学条件，以及真机执行前需要做多少校准。外观接近、多次通过仿真和真机稳定成功是不同证据。摘要没有给出各模块单独变化的对照，无法把总改进归因给某一次接触修正。

- **判断**：值得读到轨迹迁移和接触验证的细节，因为能否复用这套做法取决于仿真验证如何约束真机动作。

## 研究关联

如果一段示范主要告诉你接触顺序和操作目标，可以先把这些信息变成可测试的程序，再用仿真反复产生成功轨迹。这样同一份技能程序既可供智能体调用，也可用来生成动作训练数据。

### 下一步读哪里

先查场景参数如何从视频得到，多视角约束和 MuJoCo 测试各用什么标准。再分别看程序直接上真机和仿真训练策略迁移的任务与成功率，重点核查初始物体位姿和形状发生改变时是否需要重新调试。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 Sim2Real
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Demo2Skill Equipping Robo-Use Agents with Dexterous Skills through Demonstration.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robo-use agents can accumulate reusable skills, but learning dexterous manipulation from scratch is costly. Egocentric human videos offer interaction priors whose transfer requires interactive scene reconstruction and cross-embodiment motion adaptation. We present Demo2Skill, a Real-to-sim-to-real framework that converts demonstrations into executable trajectories and callable skills. Agentic code-based Real2Sim grounds a parameterized scene in video, then refines its geometry and dynamics through multi-view comparison and MuJoCo tests, retaining verified modeling procedures. Agent-driven dexterous trajectory synthesis organizes operations, transfers hand motion to the robot, and refines contact through simulation while preserving task goals. Dexterous skill acquisition adapts verified programs across varied object geometries and uses successful rollouts for vision-language-action policy training. Experiments show improved reconstruction and task execution, direct physical robot transfer, policy transfer from simulation, and skill reuse by a robo-use agent.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39453v1
- Authors: Zijian Xiao, Jinkun Hao, Yibin Liu, Zipeng Ye, Zilin Zhou, Zihan Gao, Yuchen Xie, Ran Yi
- Published: 2026-11-29T08:36:56Z
- Age days: 1

</details>
