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
url: "https://arxiv.org/abs/2612.41209"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 36
created: 2026-12-26
concepts: ["智能体 Agent", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

> [!summary] 这篇论文到底做了什么（基于摘要）
> AWKN-Mark 把人形机器人的长任务拆成连续计分的阶段，让两个都没完成任务的策略也能分出差别。它还用真机结果检查仿真能否选出表现更好的策略。

## 问题

人形机器人搬运物体时，要边走边保持平衡，还得对准、调整抓握、准确放置。一个策略刚走近目标就失败，另一个已经拿起物体却放偏了，按整项任务计分可能都是零。这样的结果很难告诉开发者下一步该改哪项能力。

### 用一个例子理解

理解用例（非论文实验）：让人形机器人走到桌旁，把盒子搬上货架。评估器依次检查是否走近、对准、抓稳和放好。两个策略都没放成功，但一个已抓稳，另一个还没对准，输出的阶段记录就能区分它们。

## 创新点或方法

AWKN-Mark 为 EngineAI T800 Pro 上的任务设置阶段性物理完成条件。执行过程中，评估器检查机器人是否已经达到当前阶段的要求，达到后自动切换到下一条指令，整段操作保持连续。这样既能记录最终成败，也能统计策略走到了哪里。这是一套评测方法，摘要没有说明各策略如何训练。作者还用真实测量校准模拟器，再把已有策略直接放进仿真，检查排名能否复现。

### 方法如何工作

1. 把长任务拆成可用物理状态判断的阶段，使每个中间进展都能被记录。
2. 执行时持续检查完成条件，满足后自动推进指令，避免人工打断改变机器人状态。
3. 汇总阶段得分，并改变初始条件重复测试，定位哪些操作最容易受扰动影响。
4. 用真实测量校准仿真，再比较同一批策略在真机与仿真中的表现，检查筛选结果是否可信。

### 必要术语

- 全身移动操作：机器人同时协调行走、平衡和手部操作，任务的不同阶段彼此影响。
- 阶段分：根据完成的中间步骤衡量任务进度，用来区分最终成败相同的策略。
- 零样本真机到仿真评测：把已有真机策略直接拿到仿真中测试，检查其表现能否在模拟环境中复现。

## 证据

据摘要，基准包含 18 个任务、62 个计分阶段和 1,800 条遥操作示范。六种方法共经历 4,320 次仿真试验。在整任务成功率相同的 61 组两两比较中，48 组能通过平均阶段分看出差异。改变初始条件后，六种方法在抓握调整和放置阶段的完成率降幅都大于接近和对准阶段。真机到仿真的验证涉及 Awaken-HI 和 GR00T N1.7，四个任务的策略排名全部一致，其中 Awaken-HI 每项仿真分数与真机相差不超过 10 个百分点。

## 局限

真机排名验证只覆盖两种策略和四个任务，把仿真用于更多策略筛选之前还需验证。另一个关键问题是后续阶段的统计分母，前面失败导致没机会尝试放置，也可能影响放置阶段的完成率。

- **判断**：值得细读阶段完成条件和计分规则，尤其适合解决长任务成功率接近零、难以判断策略有没有进步的问题。

## 研究关联

改进长任务策略前，可以先看各阶段在初始条件变化后分别掉了多少分。如果机器人仍能顺利靠近，但调整抓握频繁失败，就有理由优先检查手与物体的相对位置和接触控制。

### 下一步读哪里

优先核查阶段分是否加权、未到达阶段如何计分，以及自动切换指令会给策略多少额外提示。再看真机校准使用哪些测量，排名验证是否覆盖不同失败类型。

- **概念**：智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/AWKN-Mark A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.41209v1 Announce Type: cross Abstract: Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations. The evaluator automatically advances to the next instruction when the robot meets the physical criteria for stage completion, enabling fine-grained evaluation without interrupting task execution. We evaluated six methods in 4,320 simulation trials. In 48 of 61 pairwise comparisons with identical whole-task success rates, mean stage scores revealed differences in how far the methods progressed. Under shifted initial conditions, all six methods showed larger drops in completion rates for grasp adjustment and object placement than for approach and alignment. We calibrated the simulator against real-world measurements and conducted a zero-shot real-to-sim evaluation of Awaken-HI and GR00T N1.7. Simulation preserved their real-world ranking on all four tasks. For Awaken-HI, simulated scores were within 10 percentage points of real-world scores on every task. AWKN-Mark enables researchers to evaluate humanoid loco-manipulation at scale, identify which skills need improvement, and screen policies for real-world deployment.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.41209
- Authors: Haoyin Fan, Yifan Zhang, Xu Yang, Zilong Huang, Xianyu Shu, Longtao Zeng, Hao Chen, Mengjun Chao, Boren Jiang, Ke Tang, Yucheng Zhang, Shuiqi Cheng, Jiarong Feng, Kai Wang, Zilong Zhang, Yi Liu, Jian Yin, Tianyuan Wei, Chujie Qin, Jingbo Gong, Qibin Hou, Han Qi, Shengsheng Qian, Li Zhang, Peng Lu, Chao Yu, Daquan Zhou, Liyun Li, Xuanyi Li
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
