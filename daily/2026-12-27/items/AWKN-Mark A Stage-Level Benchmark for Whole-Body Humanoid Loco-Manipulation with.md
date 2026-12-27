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
url: "https://arxiv.org/abs/2612.41209v1"
published: "2026-12-24T16:24:52Z"
age_days: 2
score: 36
created: 2026-12-27
concepts: ["智能体 Agent", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

> [!summary] 这篇论文到底做了什么（基于摘要）
> AWKN-Mark 把人形机器人的长任务拆成能根据物理条件自动判定的阶段，记录机器人究竟走到了哪里。它还用真机成绩检查仿真中的策略排名是否可信。

## 问题

人形机器人要一边移动和保持平衡，一边抓取、调整并放置物体。两个策略最终都失败，一个可能连目标都没靠近，另一个只差最后放稳。整项成功率把这些差别抹掉了，而如果仿真排名和现实相反，用它筛选策略也会误导决策。

### 用一个例子理解

理解用例（非论文实验）：让人形机器人走到货架旁，拿起盒子并放上推车。评测器依次检查接近、对齐、抓稳和放置。若盒子最后滑落，记录仍能区分它与始终没走到货架旁的策略。

## 创新点或方法

作者为 EngineAI T800 Pro 建立分阶段仿真评测。执行过程中，评测器持续检查当前阶段的物理完成条件，满足后自动切换到下一条指令，因此无需暂停任务就能记录进度。作者还用现实测量校准仿真器，把已有策略直接放入仿真，比较它们在两个环境中的成绩和排名。摘要没有说明各策略的训练配方或阶段得分的具体权重。

### 方法如何工作

1. 把长任务拆成具有可观测物理完成条件的阶段，让中间进展可以计分。
2. 机器人连续执行时自动检查条件，达标就切换指令，保留完整任务中的动作衔接。
3. 汇总阶段得分并改变初始条件，找出整项成绩相同的策略在哪一步拉开差距。
4. 用现实测量校准仿真器，再对照已有策略的真机成绩，检查仿真能否保留策略排名。

### 必要术语

- 全身移动操作：机器人同时协调行走、平衡和手部操作；这是基准要覆盖的能力。
- 阶段完成条件：判定某一步真正做完所需满足的物理要求；用于自动计分和切换指令。
- 零样本现实到仿真评测：把现实中已有的策略直接放进仿真检验，不为这次测试额外适配策略；用于检查仿真评价与现实表现是否一致。

## 证据

据摘要，基准含 18 个任务、62 个计分阶段和 1,800 条遥操作示范。六种方法共接受 4,320 次仿真试验。在整项成功率相同的 61 组两两比较中，48 组能用平均阶段分区分进度。改变初始条件后，六种方法在抓取调整和物体放置上的完成率降幅都大于接近和对齐。Awaken-HI 与 GR00T N1.7 在四项任务上的真机排名均被仿真保留，其中 Awaken-HI 每项仿真与真机得分相差不超过 10 个百分点。

## 局限

两种策略在四项任务上排名一致，支持在这些条件下用仿真初筛。推广到更多策略和任务仍需验证。阶段完成率还要看分母如何定义，前面失败得多也可能影响后面阶段的统计。

- **判断**：值得精读阶段判据和真机校准实验，尤其适合借鉴如何让低成功率任务也能提供明确的改进方向。

## 研究关联

当整项成功率长期接近零时，阶段分仍能告诉你改动有没有让机器人走得更远。还可以按阶段比较初始条件变化带来的损失，决定下一轮示范是多采集接近目标的过程，还是多采集抓住后调整物体的动作。

### 下一步读哪里

先核查每个阶段是否要求物体稳定保持一段时间、失败后能否回退，再看阶段完成率的分母、真机重复次数，以及校准和验证是否使用独立数据。

- **概念**：智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/AWKN-Mark A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations. The evaluator automatically advances to the next instruction when the robot meets the physical criteria for stage completion, enabling fine-grained evaluation without interrupting task execution. We evaluated six methods in 4,320 simulation trials. In 48 of 61 pairwise comparisons with identical whole-task success rates, mean stage scores revealed differences in how far the methods progressed. Under shifted initial conditions, all six methods showed larger drops in completion rates for grasp adjustment and object placement than for approach and alignment. We calibrated the simulator against real-world measurements and conducted a zero-shot real-to-sim evaluation of Awaken-HI and GR00T N1.7. Simulation preserved their real-world ranking on all four tasks. For Awaken-HI, simulated scores were within 10 percentage points of real-world scores on every task. AWKN-Mark enables researchers to evaluate humanoid loco-manipulation at scale, identify which skills need improvement, and screen policies for real-world deployment.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.41209v1
- Authors: Haoyin Fan, Yifan Zhang, Xu Yang, Zilong Huang, Xianyu Shu, Longtao Zeng, Hao Chen, Mengjun Chao, Boren Jiang, Ke Tang, Yucheng Zhang, Shuiqi Cheng, Jiarong Feng, Kai Wang, Zilong Zhang, Yi Liu, Jian Yin, Tianyuan Wei, Chujie Qin, Jingbo Gong, Qibin Hou, Han Qi, Shengsheng Qian, Li Zhang, Peng Lu, Chao Yu, Daquan Zhou, Liyun Li, Xuanyi Li
- Published: 2026-12-24T16:24:52Z
- Age days: 2

</details>
