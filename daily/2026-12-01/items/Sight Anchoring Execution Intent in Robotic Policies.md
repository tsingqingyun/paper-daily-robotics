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
url: "https://arxiv.org/abs/2611.39515v1"
published: "2026-11-29T10:17:49Z"
age_days: 1
score: 31
created: 2026-12-01
concepts: ["世界模型", "视觉语言动作模型 VLA"]
---

# Sight: Anchoring Execution Intent in Robotic Policies

> [!summary] 这篇论文到底做了什么（基于摘要）
> Sight 让双臂机器人在后训练时学会按指令选对手臂和物体。它把指定的手臂和目标写进指令，再用对应的图像区域监督策略的注意力。

## 问题

在双臂和多个相似物体同框时，策略可能做出流畅的抓取，却抓错瓶子或用了另一只手。训练中常见的场景与动作搭配可能压过语言里的具体要求，所以会做抓取和会遵守手臂、目标的指定是两项能力。

### 用一个例子理解

理解用例（非论文实验）：输入是桌上两个瓶子的多视角画面和“用左手拿靠近托盘的瓶子”。后训练时，离线预测器依据同一指令定位左侧末端执行器与对应瓶子，用这些区域监督策略。部署时给策略完整画面和指令，期望输出左手伸向指定瓶子的动作。

## 创新点或方法

Sight 先用 ECR 把任务、执行手臂和可区分的目标写进策略与离线区域预测器共用的语言条件。再用 ICSA 将这组指派落实到目标与末端执行器的图像区域，监督策略的注意力。单臂操作用头部视角和活动手腕视角做监督，双臂同时操作用全部三个视角。部署时保留原接口和完整 RGB 输入，区域预测器用于离线训练。

### 方法如何工作

1. 把任务、执行手臂和可区分的目标写进同一条条件，统一区域预测器和策略对指令的解读。
2. 跟着指派生成末端执行器和目标的区域先验，选取对应的训练视角监督注意力。
3. 用完整画面完成后训练，并沿用原部署接口，让策略在执行时根据图像和语言输出动作。

### 必要术语

- ECR：把任务、手臂和目标一起写进语言条件的表示；本文用它把指派说清楚。
- ICSA：将指派转成目标与末端执行器区域的训练方法；本文用这些区域指导注意力。

## 证据

摘要报告，集成到 π₀.₅ 后，RoboTwin 2.0 四项仿真任务的平均成功率提高 13.75 个百分点，相对增幅为 34.0%。多加两个干扰瓶时从 8% 升到 16%。使用同样的显式指令，完整 Sight 比只用 ECR 后训练高 11.50 个百分点。在 Tianji M6 真机上，指定手臂、选择目标和联合指派的平均成功率经取整后从 47% 升到 83%。用于 OpenVLA-OFT 时，平均成功率从 11.25% 升到 21.50%，摘要未注明这组数字的具体环境。

## 局限

作者报告多加两个干扰瓶后成功率仍只有 16%。我会核查真实场景中各类错误的数量和区域预测出错时的影响。同指令对照支持新增训练组件在所测仿真设置中的作用，注意力监督是否直接减少了选错对象，还要看分类型错误。

- **判断**：值得读到 ECR-only 对照和真机失败拆分，这两处有助于判断区域监督到底修正了哪类错误。

## 研究关联

想知道错误来自选错对象还是动作技术不足，可以分别测试手臂指定、物体指定和两者同时指定。若模型常把动作做对却选错对象，可以尝试在训练中用对应区域监督指令落到哪里。

### 下一步读哪里

先查 ECR 如何描述相似物体，区域预测器如何处理遮挡和错误预测，再查注意力损失加在哪里。最后对照仿真消融和真机计分规则，确认成功率是否同时要求手臂正确、目标正确和操作完成。

- **概念**：世界模型 视觉语言动作模型 VLA
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Sight Anchoring Execution Intent in Robotic Policies.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Task-specific post-training equips robotic policies with complex manipulation skills, yet executing a feasible motion does not ensure acting on the instructed object with the instructed arm. In dual-arm, multi-object scenes, familiar scene-action associations can compete with language and lead to unintended execution choices. We introduce Sight, a post-training framework that grounds execution intent through a common arm-target assignment. Embodied Collaborative Representation expresses the task, executing arm, and distinguishable target in the language condition used by both the policy and the offline region predictor. Interaction-Centric Spatial Anchoring translates this assignment into target-and-end-effector region priors and assignment-conditioned attention supervision: the head and active wrist provide supervision for single-arm operations, and all three views for simultaneous dual-arm operations. Sight retains complete RGB inputs and the original deployment interface. Integrated into $π_{0.5}$, it improves mean success on four RoboTwin 2.0 tasks by 13.75 percentage points (34.0% relative). With two additional distractor bottles, success increases from 8% to 16%. On the Tianji M6 robot, rounded mean success across arm specification, target selection, and joint assignment increases from 47% to 83%. Under the same explicit language, Sight exceeds ECR-only post-training by 11.50 points in simulation. Applied to OpenVLA-OFT, Sight raises mean success from 11.25% to 21.50%, a gain of 10.25 points.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39515v1
- Authors: Yifan Wang, Yilong Qiu, Shuo Bao, Yuchen Huang, Han Yu, Jintao Xu, Minghua Liu, Shuo Tian, Ling Tak Chung, Jiangtao Wang, Xinzhou Wang, Fuchun Sun
- Published: 2026-11-29T10:17:49Z
- Age days: 1

</details>
