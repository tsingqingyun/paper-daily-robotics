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
url: "https://arxiv.org/abs/2612.28978v1"
published: "2026-12-17T15:51:15Z"
age_days: 2
score: 31
created: 2026-12-20
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> ForceLab 把机器人接触操作放进一套统一的仿真测试中，弄清楚力觉该怎样接入控制策略。一个很实用的发现是，给机器人看最近一段时间的受力变化，比只给当前读数更有效。

## 问题

机器人把零件插入孔位时，视觉可以告诉它大致对齐了没有，却很难判断零件正在顺利滑入、刚刚碰到边缘，还是已经卡死。力传感器能补充这些信息，但不同研究使用的相机、力觉输入、控制方式和示范数据各不相同，很难判断某种力觉处理方法究竟好在哪里。

### 用一个例子理解

理解用例（非论文实验）：机械臂把插头推入插座，当前画面看起来已经对齐。策略同时读到最近几次侧向受力持续增大，据此输出稍微退回、横向调整再推进的动作。

## 创新点或方法

ForceLab 设计了八项仿真任务，覆盖稳定持握、接触感知与调节、受约束装配和持续滑动接触。作者统一视觉、力和力矩以及动作接口，匹配示范数据、训练预算和评测方式，再分别改变受力信息的编码、与视觉融合的方式以及输入历史长度。训练时让策略从相同条件的示范中学习，推理时比较只接收当前受力和接收连续多步受力的策略。具体采样频率和融合网络结构，摘要未说明。

### 方法如何工作

1. 在统一仿真环境中收集匹配的视觉、受力和动作示范，减少实验条件差异。
2. 改变力觉编码和融合方式，比较策略怎样利用视觉之外的接触信息。
3. 固定策略架构，分别输入当前读数和连续多步读数，单独检验时间信息的作用。
4. 让策略执行操作，同时记录完成情况与接触过程，判断它能否在完成任务时控制好接触。

### 必要术语

- 力与力矩（F/T）：物体施加的推拉作用和使物体旋转的作用；帮助机器人感知碰撞、偏斜和挤压。
- 力历史：最近若干时刻的受力记录；让策略有机会识别受力变化趋势。
- 混合专家（MoE）：让多个专门处理不同情况的子网络分担计算；本文用它融合力觉等信息，具体分工机制需看正文。

## 证据

摘要报告，在四项代表任务上，利用力觉的混合专家融合方法取得最高平均成功率和最好的接触过程指标。固定架构后，多步力输入比单步输入的八任务平均成功率高 11.50 个百分点。与完全不用力觉的基线相比，采用该设置的 Diffusion Policy 和 GR00T N1.7 分别提高 24.38 和 23.50 个百分点。后两组比较同时包含接入力觉的收益，不能全部归给历史信息。

## 局限

这些结果来自仿真。真实传感器的漂移、噪声以及与相机的时间差，可能改变力历史的作用。我还会核查各任务的收益分布，以及所谓接触过程更好具体对应哪些指标，尤其是有没有减少过大的接触力。

- **判断**：值得精读对照实验设计，尤其是固定架构比较单步与多步力输入的部分，它最直接地回答了力历史有没有用。

## 研究关联

同样的受力读数，可能来自刚碰到物体，也可能来自持续挤压。最近一段时间的变化能帮助策略区分这些状态。做接触任务时，值得把“是否需要力觉”和“需要多长的力觉历史”拆开测试，避免把输入信息增加带来的收益误算给网络结构。

### 下一步读哪里

先看八项任务分别需要感知什么接触状态，再核查历史窗口覆盖的实际时间、各模态如何同步，以及四任务融合结果能否延伸到另外四项任务。摘要提供了公开代码地址。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-20/ForceLab A Benchmark for Exploring Force Integration in Contact-Rich Manipulatio.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Force/torque feedback complements vision and helps robots regulate contact in manipulation. Yet varying observation and control settings across studies hinder comparing policy force integration. We introduce ForceLab, an eight-task simulation benchmark spanning stable holding, contact sensing and regulation, constrained assembly, and sustained sliding contact. It unifies visual, force/torque, and action interfaces with matched demonstrations, training budgets, and evaluation. We compare force encoding and fusion architectures and study the role of force history. On four representative tasks, force-aware mixture-of-experts fusion yields the highest mean success and best contact-process metrics. With a fixed architecture, multi-step force inputs boost eight-task mean success by 11.50 percentage points (pp) over a single step. For Diffusion Policy, a vision-action policy, and GR00T N1.7, a vision-language-action model, this setup raises eight-task mean success by 24.38 and 23.50 pp over force-free baselines, respectively. Our findings guide force-aware policy design, and ForceLab offers a reusable testbed to explore and evaluate force integration under diverse contact conditions. The benchmark and code are publicly available at https://github.com/Linqi-Han/ForceLab.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.28978v1
- Authors: Linqi Han, Yifu Yuan, Yaoting Huang, Shuoheng Zhang, Xianze Yao, Jiarui He, Chengwen Li, Pengyi Li, Hongyao Tang, Yan Zheng, Jianye Hao
- Published: 2026-12-17T15:51:15Z
- Age days: 2

</details>
