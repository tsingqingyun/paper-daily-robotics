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
url: "https://arxiv.org/abs/2612.40976v1"
published: "2026-12-24T13:37:56Z"
age_days: 2
score: 31
created: 2026-12-27
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA"]
---

# $η_0$: On the Emergence of Robot Use Capabilities in Agentic Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> ETA0 让模型自己决定机器人下一步该测什么、怎么动，并根据动作结果修改计划。作者还把仅用仿真轨迹微调的版本单独拿出来，检验它遇到新环境和真机干扰时能否调整行为。

## 问题

机器人伸手去抓东西时，物体可能已经被挪走。此时它要发现原计划失效，重新获取有用信息，再决定怎么抓。论文追问的是，这种根据现场变化使用机器人的能力，有多少可以靠仿真中的成功示范学到？摘要没有具体分析其他模型失败的机制。

### 用一个例子理解

理解用例（非论文实验）：目标是把杯子放上杯垫。机器人先确定杯子位置并伸手，随后发现抓取位置已空，于是重新测量杯子所在位置，调整机械臂，再抓起杯子放到杯垫上。

## 创新点或方法

作者通过 OpenETA 给仿真和实体机器人提供共同的操作接口。训练时，一条路线直接用 LIBERO 的成功轨迹微调基础模型，另一条路线混合真实和仿真数据。推理时，27B 的 ETA0 接收目标，自行决定要测量的信息和运动方式，每次运动后再利用结果修订计划。这样，模型有机会在执行途中发现目标变化。接口具体能测什么、底层运动如何实现，摘要未说明。

### 方法如何工作

1. 把成功操作轨迹用于微调，让模型接触目标、机器人操作及其结果之间的关系。
2. 执行新目标时，模型选择要获取的信息，为下一次运动提供依据。
3. 通过共同接口控制机器人并接收运动结果，使模型能检查当前状态。
4. 依据新状态修改计划，继续测量或运动，直到完成目标。摘要未说明终止条件如何判定。

### 必要术语

- OpenETA：仿真和真机共用的机器人操作接口；模型通过它获取信息并指挥运动。
- 闭环控制：每次行动后用实际反馈修正后续行动；这里使机器人有机会应对执行途中发生的变化。
- 一次示范迁移：只看一次示范，就把观察到的技能用于另一项任务；本文用从写数字到写字母的行为展示这一现象。

## 证据

据摘要，仅用 LIBERO 的 38 个任务、2,083 条成功轨迹微调后，24 个 RoboCasa 厨房任务的成功率从 25.0% 升至 50.4%。遍历轨迹两轮后，该版本在 LIBERO 达到 85.5%，完整模型为 88.5%。真机 Franka 伸手途中积木被挪动，仅仿真微调版 5 次均重新找到积木并放入托盘。混合训练版完成 29/30 次 Franka 试验，还能协调训练时未见的 Piper 双臂。LIBERO-Pro 任务改变时，ETA0 成功率为 81.0%，三种 VLA 的已发表结果为 0.0% 至 0.8%。摘要另报告，看过一次机械臂写数字 2 后，模型无需再训练便写出了 ETA。

## 局限

真机积木实验只有 5 次，说明这种纠错行为确实出现过，尚不足以估计面对各种干扰时的可靠性。仅仿真微调也不能排除基础模型预训练的贡献。与已发表 VLA 成绩比较时，还需核查双方可用的感知和控制接口。

- **判断**：优先精读 OpenETA 的接口定义和仅仿真微调实验，它们决定了我们能把多少成功归因于模型自己的决策。

## 研究关联

值得借鉴的是把“执行中发生变化”单独设计成测试条件。常规抓取成功只能说明机器人完成了任务，中途挪走物体还能检验它是否会重新寻找目标、放弃已经失效的动作。

### 下一步读哪里

先查 OpenETA 会直接返回物体坐标，还是需要模型从观测中推断。再核对任务改变的具体方式、对照模型的操作权限，以及写字示范向模型展示了哪些信息。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/$η_0$ On the Emergence of Robot Use Capabilities in Agentic Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

We introduce $η_0$ (ETA0), a 27B agentic model for robot use. In the ETA System, $η_0$ controls simulated and physical robots through a shared interface called OpenETA. Given a goal, the model decides what to measure and how to move the robot, then uses the result of each motion to revise its plan. To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks. This raises success on 24 RoboCasa kitchen tasks from 25.0% to 50.4%. On a physical Franka arm, the simulation-only variant finds a block moved mid-reach and places it in the tray in all five trials. After two passes over the recorded trajectories, this variant reaches 85.5% on LIBERO, close to the full model's 88.5%. Trained on both real and simulated data, $η_0$ completes 29 of 30 Franka trials and coordinates two arms on a Piper platform unseen during training. On LIBERO-Pro, $η_0$ succeeds in 81.0% of trials where the task changes, compared with published rates of 0.0-0.8% for three vision-language-action (VLA) models. We also observe one-shot skill transfer. After seeing the arm write the digit 2 once, $η_0$ writes ETA on a whiteboard without further training.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40976v1
- Authors: Yifei Zhang, Zezheng Huai, Jinhao Wu, Yitong Chen, Yubang Wang, Yang Wang, Changyi Li, Yuhao Xu, Haocheng Xu, Jiahao Lu, Shicheng Fang, Sixian Li, Haozhe Zhang, Xuyang Ge, Lei Xiao, Pengfang Qian, Qiming Fan, Yikang Zhou, Jingjing Gong, Yang Gao, Jing Huo, Jie Tang, Hechang Chen, Yuxin Wang, Kai Lv, Xipeng Qiu
- Published: 2026-12-24T13:37:56Z
- Age days: 2

</details>
