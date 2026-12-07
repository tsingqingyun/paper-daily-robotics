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
url: "https://arxiv.org/abs/2612.06159v1"
published: "2026-12-03T17:45:35Z"
age_days: 3
score: 28
created: 2026-12-07
concepts: ["智能体 Agent", "世界模型", "机器人学习"]
---

# RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model

> [!summary] 这篇论文到底做了什么（基于摘要）
> RoboMo 从文字或音乐生成较长的人形全身动作，再用机器人跟踪这些动作时的误差改进生成。跟踪误差能穿过可微世界模型向生成端反馈，让生成器更倾向于输出机器人跟得上的轨迹。

## 问题

预设轨迹和遥操作可以提供运动目标，但自主系统还得把高层指令变成长段动作。长文本里的动作需要依次完成，段与段之间也得接得顺。即使一串关节姿势看起来自然，整机在实际惯性和接触条件下也可能跟不上，所以只检查姿态和过渡还不够。

### 用一个例子理解

理解用例（非论文实验）。输入是“向左跨一步，转身，再抬手”。系统先生成三个动作段并补出过渡。如果模拟跟踪发现跨步结束时转身太急，跟踪误差就参与优化生成器。预期输出是一条仍按该顺序完成、但转身前留出可执行过渡的全身轨迹。

## 创新点或方法

已有控制系统多从现成轨迹起步。RoboMo 从文本抽取语义、从音乐抽取不同时间尺度的特征，再用条件扩散从噪声生成潜在动作序列。对长文本，系统拆出局部语义段，分别生成动作，再用相邻动作的上下文预测过渡。动作遮蔽把按条件生成和补全运动统一起来。物理反馈优化阶段，跟踪策略在可微机器人世界模型里试着追踪生成的轨迹，跟踪误差沿模拟过程反传，引导生成分布向更易执行的轨迹移动。生成时以文字或音乐为输入，摘要未说明部署时每条新轨迹是否还要再做物理优化。

### 方法如何工作

1. 按输入类型抽取文本语义或音乐时间特征，为动作生成提供条件。
2. 用扩散模型生成潜在动作。面对长文字指令，逐段生成并预测相邻动作的衔接。
3. 让跟踪策略在机器人世界模型中追踪候选轨迹，记录身体实际响应与目标轨迹的差距。
4. 将误差穿过可微模拟传回生成端，使以后采样更倾向于生成可追踪的全身运动。

### 必要术语

- 条件扩散：按给定条件逐步去噪来生成数据；在本文中用文字或音乐引导动作序列生成。
- 动作遮蔽：隐去部分运动内容，让模型根据可见信息生成缺失部分；在本文中把动作生成与运动预测放进同一机制。
- 可微世界模型：允许误差沿模拟过程反向传播的预测模型；在本文中把跟踪偏差转成生成端的优化信号。

## 证据

摘要报告，文字动作生成和音乐舞蹈实验展示了多样的长时程全身动作。作者还报告，仿真和真机结果显示，加入跟踪策略引导的物理反馈后，生成动作更容易执行。摘要未给基线、动作时长、跟踪误差、稳定性指标或真机测试范围。它支持作者所报告条件下的改善方向，尚难判断哪些动作受益最大，以及真机收益有多大。

## 局限

摘要明确指出运动学上合理的动作也可能难以稳定执行。仍需核查物理反馈是否会牺牲指令一致性或动作多样性，以及优化是否过度依赖当前的跟踪策略和机器人模型。

- **判断**：值得读到跟踪误差的反传路径和仿真、真机对应结果，它们决定物理反馈能否作为生成器的有效学习信号。

## 研究关联

若下游控制器总在某类轨迹上追踪失误，可以用这些误差信号修改上游生成分布。这个做法尤其适合生成模型能输出许多合理候选、但执行器只跟得上其中一部分的场景，前提是模拟误差能反映实际跟踪难度。

### 下一步读哪里

先查遮蔽机制怎样构造过渡预测任务，再查跟踪误差定义、梯度更新的对象和推理时的计算量。看实验时核对采用同一跟踪器比较优化前后的结果，并检查动作是否仍符合原指令。

- **概念**：智能体 Agent 世界模型 机器人学习
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/RoboMo Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional diffusion model to denoise Gaussian noise and generate latent motion sequences. To support long-horizon generation, a motion masking mechanism unifies conditional motion generation and motion prediction. Building on this mechanism, semantic decomposition breaks long textual instructions into local semantic segments and generates corresponding motion segments, while context-conditioned motion prediction generates smooth transitions between consecutive segments. However, kinematic plausibility alone does not guarantee stable physical execution. To address this issue, we construct a differentiable robot world model guided by a motion tracking policy to perform dynamical rollouts of generated motions. The resulting tracking errors are backpropagated through the differentiable model to guide the generated motion distribution toward dynamically feasible regions. Extensive experiments on text-driven motion generation and music-driven dance generation demonstrate that RoboMo generates diverse, long-horizon whole-body motions. Simulation and real-world results further show that the proposed motion-tracking-policy-guided physical feedback optimization improves the physical executability of generated motions. Project website:https://Robo-Mo.github.io.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06159v1
- Authors: Chenhui Dong, Zhipeng Wang, Haozhe Xu, Wenhao Feng, Yifei Zhao, Yanmin Zhou, Bin He
- Published: 2026-12-03T17:45:35Z
- Age days: 3

</details>
