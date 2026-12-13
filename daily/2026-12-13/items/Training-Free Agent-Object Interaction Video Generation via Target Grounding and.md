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
url: "https://arxiv.org/abs/2612.16660v1"
published: "2026-12-10T12:36:09Z"
age_days: 2
score: 28
created: 2026-12-13
concepts: ["智能体 Agent"]
---

# Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance

> [!summary] 这篇论文到底做了什么（基于摘要）
> AMG 和 BLG 让冻结的图生视频模型从一张图生成指定物体的交互。AMG 在生成早期引导模型找对目标，BLG 再调节运动信号，让接触和操纵更可能持续下去。

## 问题

给模型一张含多个物体的图，再要求画面里的角色操作其中一个。模型得先选对实例，还得生成从接近、接触到完成动作的连续过程。普通图生视频模型只靠文字容易选错物体。已有目标感知方法要用整理过的数据微调，而且即使定位成功，角色也可能碰一下就停，没完成操纵。

### 用一个例子理解

理解用例（非论文实验）：输入一张机械臂面对红、蓝两个抽屉的图，要求拉开蓝抽屉。早期引导让生成过程指向蓝抽屉，随后对运动信号做频率混合。输出视频可以逐段检查机械臂是否抓住蓝色把手、是否维持接触，以及抽屉最后有没有拉开。

## 创新点或方法

论文把训练阶段加入的目标约束移到推理时。Attention-Mass Guidance（AMG）优化早期视频潜变量，引导模型对准指定物体。Blended Low-Pass Guidance（BLG）选择性地混合频率成分，目标是改善交互运动。这两步各管一个容易失败的环节，生成器沿用预训练权重。摘要未说明目标如何传给 AMG、BLG 沿哪个维度做频率处理，以及两种引导在哪些去噪步介入。

### 方法如何工作

1. 把单张图和交互指令交给预训练图生视频模型，利用其已有的运动先验。
2. 用 AMG 调整早期潜变量，让后续生成对准指定的物体实例。
3. 用 BLG 选择性混合频率成分，引导后续接触与操纵。摘要只说明到此，混合公式和具体时机需查正文。
4. 用冻结模型生成视频，再观察目标选择、接触能否维持和动作是否完成。

### 必要术语

- 视频潜变量：生成器内部逐步更新的压缩表示；AMG 在生成早期直接改它。
- 注意力质量（Attention Mass）：分给某个目标的合计注意力权重；AMG 用它引导目标定位。
- 低通引导：通过选择性保留较低频率的成分调整信号；BLG 把频率混合用于交互运动。

## 证据

摘要称，在单图生成智能体与物体交互视频的实验中，方法相对一个基于训练的基线改进了持续接触和操纵表现，同时保持了较强的时间一致性与视觉质量。摘要没有给数据集、动作和目标类别、基线名称、评分规则或分数，也未说明质量结论采用了哪种对照。现有描述支持所测视频上的比较，定位、持续接触和动作完成各自改善多少仍不清楚。

## 局限

方法依赖冻结模型已有的运动先验。我的待核查问题是遮挡或目标外观很相似时能否选对，以及需要短促、快速接触时频率混合是否会损失动作细节。摘要里的接触与操纵发生在生成视频中，真机接触力和动作可执行性属于另外的验证范围。

- **判断**：值得读 AMG 与 BLG 各自的消融，尤其要看固定目标正确率后，BLG 是否仍能提高动作完成率。

## 研究关联

评估这类生成时，可以分开记三件事：角色是否选中正确实例，是否在动作所需的时段持续接触，物体是否发生指令要求的变化。这样才能区分模型找对了东西和模型做成了事，也能判断推理时引导该改哪一步。

### 下一步读哪里

先查目标位置怎样进入 AMG 的目标函数，再查 BLG 混合的是哪些信号与频段。看结果时追踪接触与操纵分别怎么评分，特别是短暂碰到目标会得多少分。

- **概念**：智能体 Agent
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/Training-Free Agent-Object Interaction Video Generation via Target Grounding and.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Recent advances in Image-to-Video (I2V) models have expanded their applicability beyond general video generation, including agent-object interactions directly from a single image. Using learned motion priors, these models can infer how an embodied agent approaches and manipulates a target object without predefined trajectories. However, general I2V models struggle to identify a specific target instance from text alone. To address this, recent target-aware methods rely on costly fine-tuning on curated datasets, yet they mainly focus on locating the target and still often fail to complete the prompted actions. To bridge this gap without costly model retraining, we propose a training-free framework that guides a frozen pretrained I2V model at inference time. Specifically, we introduce Attention-Mass Guidance (AMG) to optimize early video latents and locate the intended object, while Blended Low-Pass Guidance (BLG) improves interaction motion through selective frequency blending. Extensive experiments demonstrate that our method outperforms the training-based baseline in sustained contact and manipulation while maintaining strong temporal consistency and visual quality.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16660v1
- Authors: Jaehyun Lee, Nojun Kwak
- Published: 2026-12-10T12:36:09Z
- Age days: 2

</details>
