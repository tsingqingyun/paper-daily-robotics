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
url: "https://arxiv.org/abs/2611.40331v1"
published: "2026-11-30T03:15:07Z"
age_days: 1
score: 35
created: 2026-12-01
concepts: ["智能体 Agent", "机器人学习", "具身智能评测与基准"]
---

# Pixel Code Policy: Discovering Simple Visuomotor Programs from Demonstrations

> [!summary] 这篇论文到底做了什么（基于摘要）
> Pixel Code Policy 用编程智能体从几十条专家示范里找出可执行的视觉与动作规则。部署时，机器人在 CPU 上直接运行这段程序，用 RGB、任务逻辑和内部状态生成动作。

## 问题

从示范学精密操作通常依赖神经视觉运动策略。在线智能体能灵活推理，却会增加推理延迟。已有程序式方法又常依赖预先定义的感知和控制接口。作者问的是，能否让智能体在学习阶段从 RGB 示范中发现任务需要的视觉线索和控制动作，再把它们写成可以快速反复调用的策略。

### 用一个例子理解

理解用例（非论文实验）：输入插销对着孔位的 RGB 画面和当前操作状态。程序根据画面中两者的相对位置先输出横向纠偏动作，对齐后切换到插入状态并输出推进动作。内部状态让下一帧接着执行插入，避免每帧都重新开始对准。

## 创新点或方法

学习阶段由编程智能体生成程序，从示范画面识别与任务相关、足够稳定的视觉特征，再拟合与这些特征对应的细粒度机器人动作。程序用任务逻辑决定何时执行哪段动作，并用内部状态记住已经发生的事。推理时运行生成的代码，读取 RGB、更新状态并输出动作，无需调用编程智能体或神经网络。摘要没说明视觉特征的候选范围、程序筛选过程和动作拟合细节。

### 方法如何工作

1. 把专家示范交给编程智能体，由它寻找可在 RGB 图像里计算的任务相关特征，供程序定位操作目标。
2. 从示范中拟合与视觉特征对应的细粒度动作，使程序能把观测转成机器人控制。
3. 把视觉计算与动作段组合进带内部状态的任务逻辑，使当前动作也能依赖此前完成的步骤。
4. 部署生成的程序，每次调用读取图像和状态、输出动作并更新状态，使控制循环可以直接在 CPU 上运行。

### 必要术语

- 视觉运动策略：把视觉观测转成机器人动作的规则；本文把这套规则写成可执行代码。
- 内部状态：程序保留的历史信息，例如当前执行到哪一步；本文用它处理长程和依赖记忆的任务。
- 模仿学习：利用专家示范学习行为；本文从示范中发现视觉特征并拟合动作。

## 证据

摘要报告，在 15 个真机任务和 RoboTwin 2.0 全部 50 个仿真基准任务上，生成程序的平均成功率高于所比较的神经策略。任务类型包括精密插入、柔性物体操作、双臂协调、长程操作和依赖记忆的交互。摘要还报告 CPU 上单次调用耗时低于 19 毫秒，并展示用一条示范或一条文字指令修改策略以适应新条件。摘要未给出平均成功率、基线名称、计时范围及少样本适配的覆盖范围。

## 局限

我会核查光照、遮挡或相机位姿变化时，程序使用的像素线索是否仍可靠，以及低于 19 毫秒的调用时间是否包含图像预处理。基准中的平均成功率差异能够比较所测策略，单凭这个均值无法确定收益来自视觉特征、动作拟合还是状态逻辑。

- **判断**：值得读到生成策略的代码实例和真机失败案例，因为这两处能看出程序到底依赖哪些可复现的视觉条件。

## 研究关联

当任务能靠稳定的视觉线索和少量历史状态来决定下一步时，可以把复杂的程序发现放在部署之前。上线后，若某一步反复失败，也能直接检查程序读到了什么特征、何时切换状态，以及当时发出了什么动作。

### 下一步读哪里

先查一个完整生成程序，弄清视觉特征、动作拟合及状态切换分别从哪里来。再核对真实任务与仿真任务的逐项对照、CPU 计时边界，以及单条示范或文字修改后究竟重测了哪些条件。

- **概念**：智能体 Agent 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Pixel Code Policy Discovering Simple Visuomotor Programs from Demonstrations.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Learning from demonstrations has enabled robots to perform complex, contact-rich manipulation, largely through neural visuomotor policies. But are neural networks absolutely necessary at inference time? Recent agentic approaches offer alternatives: online agents reason flexibly but incur high inference latency, while code-based approaches often rely on predefined perception and control interfaces. We introduce Pixel Code Policy, an imitation learning framework that uses coding agents to discover surprisingly simple visuomotor programs from dozens of expert demonstrations. The agent autonomously generates programs that identify robust, task-relevant visual features in RGB images, fits the corresponding fine-grained robot motions, and organizes both with task logic and internal state into a pure-code policy. The resulting policies perform precise insertion, deformable-object manipulation, dual-arm coordination, long-horizon execution, and memory-guided interaction, taking less than 19 ms per call on a CPU, without any use of neural networks at inference time. On 15 real-world tasks and all 50 tasks of the RoboTwin 2.0 benchmark, they achieve higher average success than the compared neural policies. Because they are explicit code, the policies can also be analyzed in detail and adapted to new conditions with a single demonstration or a text instruction. Together, these results highlight the potential of agent-discovered programs as a new basis for robot imitation learning, one that is fast, interpretable, and easy to adapt.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.40331v1
- Authors: Hanxiao Jiang, Chenhao Hong, Qinxi Yu, Yuwen Gong, Shenlong Wang, Yunzhu Li
- Published: 2026-11-30T03:15:07Z
- Age days: 1

</details>
