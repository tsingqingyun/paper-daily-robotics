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
url: "https://arxiv.org/abs/2612.12911v1"
published: "2026-12-08T10:46:58Z"
age_days: 1
score: 35
created: 2026-12-10
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews

> [!summary] 这篇论文到底做了什么（基于摘要）
> Embodied Veto 在机器人继续做当前子任务前，先让冻结的 VLA 预览自己将生成的末端轨迹。如果这段轨迹碰撞代价过高，就用同一个 VLA 预览其他候选，并切到代价最低的子任务。

## 问题

障碍可能堵住的是当前目标本身，例如某个物体已经无法安全接近。只修正动作而保留原子任务，无法解决这种阻塞。外部视觉语言规划器虽然能换子任务，却可能看不出低层策略实际会从哪个方向伸手。

### 用一个例子理解

理解用例（非论文实验）。输入是待整理的杯子、盘子和勺子，原先计划先收杯子。障碍挡在杯子前，VLA 为收杯产生的末端轨迹靠近障碍框，超过阈值。系统继续预览收盘子和收勺子，若收勺的轨迹代价最低，就先执行收勺的动作块。

## 创新点或方法

把子任务选择跟低层策略将要执行的动作直接连起来。每个动作块开始时，冻结的生成式 VLA 为当前子任务预览末端执行器轨迹，系统根据轨迹与带余量障碍框的关系打分。超过阈值时否决当前子任务，Hard Selection 按同样的预览代价挑选替代项。包装器在推理时工作，无需额外训练。摘要未说明候选如何生成、所有选项都代价过高时怎样处理。

### 方法如何工作

1. 用当前观测和子任务生成下一动作块的末端轨迹，取得该策略将如何接近目标的预览。
2. 把预览与带余量的障碍框比较，用阈值判断当前子任务是否需要否决。
3. 否决后逐个预览备选子任务，用同一代价标准挑出最低的一项。
4. 执行所选动作块，到下一块重新预览，使判断能随观测变化而更新。

### 必要术语

- 动作块：策略一次生成的一段连续动作，在本文中也是重新预览和决策的周期。
- 带余量的障碍框：在障碍几何范围外留出缓冲的盒子，在本文中用于计算轨迹代价。
- Hard Selection：触发否决后直接选预览代价最低的子任务。

## 证据

据摘要，仿真评测故意堵住默认子任务及至少一项替代任务。LIBERO-90 配微调 pi0.5、LIBERO-Goal 配 SmolVLA、CALVIN 配 X-VLA 时，Hard Selection 的无碰撞成功率依次为 0.86、0.84、0.73。比同样触发否决后盲切高 0.29 至 0.49，比 7B 视觉语言规划器高 0.16 至 0.45，对大十倍的规划器仍领先。用机器人 RGB-D 估框时，LIBERO-90 和 CALVIN 分别为 0.74 和 0.49，比各基线高 0.18 至 0.49，CALVIN 比用仿真框低 0.23。这组盲切对照直接检验了同样否决后用预览挑选的收益。

## 局限

作者明确指出全部测试在仿真中完成，包括 RGB-D 估框。单个障碍让大部分候选保持可行时，收益较小。我会核查末端轨迹代价能否覆盖肘部、夹持物和更远动作带来的碰撞风险，以及额外预览会让控制周期延长多少。

- **判断**：值得读到同否决条件下的盲切对照和 RGB-D 结果，两者分别检验候选排序的收益和障碍估计误差的影响。

## 研究关联

当多个子任务可调换顺序时，可以先问实际控制策略会怎么接近每个目标，再决定做哪个。这个办法尤其适合当前目标被堵、其他候选也未必畅通的场景，前提是动作预览对执行有预测力。

### 下一步读哪里

先查预览长度、障碍框余量和否决阈值，再核对候选集与基线是否共享。重点看 CALVIN 使用 RGB-D 框后表现下降的实例，以及没有可行候选时的控制逻辑。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/Embodied Veto for Vision-Language-Action Policies Training-Free Runtime Subtask.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Runtime obstacles can make a robot's current subtask impossible to finish without a collision. Action-level steering keeps the language plan fixed and fails when the target itself is blocked, while external vision-language planners switch subtasks without checking the trajectory that the low-level policy will execute. We hypothesise that the motion a frozen vision-language-action (VLA) policy predicts for a subtask is enough to judge whether that subtask is feasible, and we test this with Embodied Veto, a training-free wrapper for generative VLA policies. At each action chunk, the policy previews its end-effector trajectory for the active subtask against padded obstacle boxes, vetoes the subtask when the cost crosses a threshold, and switches to the candidate with the lowest previewed cost. We evaluate on three simulated benchmarks that pair LIBERO-90 with a fine-tuned pi0.5, LIBERO-Goal with SmolVLA, and CALVIN with X-VLA, with obstacles that block the default subtask and at least one alternative. Clean success, meaning success without any collision, reaches 0.86, 0.84, and 0.73 with Hard Selection, 0.29 to 0.49 above switching blindly after the same veto and 0.16 to 0.45 above 7B vision-language planners. The lead holds with ten times larger planners. With boxes estimated from the robot's RGB-D cameras on LIBERO-90 and CALVIN, Hard Selection reaches 0.74 and 0.49, still leading all baselines by 0.18 to 0.49, though 0.23 below simulator boxes on CALVIN. The gain is small when a single obstacle leaves most alternatives free, and all results are in simulation. Within these tested settings, a frozen policy's trajectory previews are sufficient to ground subtask selection.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.12911v1
- Authors: Junn Jeh Tee, Huqing Shen, Chun Yuan
- Published: 2026-12-08T10:46:58Z
- Age days: 1

</details>
