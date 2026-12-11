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
url: "https://arxiv.org/abs/2612.13848"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 38
created: 2026-12-11
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Agentic Progress Estimation for Robotic Tasks

> [!summary] 这篇论文到底做了什么（基于摘要）
> APE 通过检查夹爪、物体和接触是否发生了预期变化，判断机器人把任务做到哪一步。遇到失败时，它还给出失败时刻、失败类型和可恢复的切入点。

## 问题

外部监控器要在机器人执行时判断动作是否奏效，并在出错后给恢复程序提供信息。只看场景整体外观容易误判，例如夹爪已经抬起来，物体却留在桌上。单个进度分数也难区分两种需要不同恢复动作的情形，比如夹爪没碰到物体，或碰到了但抬起时滑落。

### 用一个例子理解

理解用例（非论文实验）。输入是机器人尝试把杯子提离桌面的观测序列。夹爪观察者看到夹爪闭合后上升，物体观察者发现杯子还在桌上，接触观察者检查是否曾抓住杯子。融合后若定位到提起前抓取失败，系统可输出失败阶段、抓取失败类型和从重新对准杯子处恢复的切入点。

## 创新点或方法

APE 把整体画面判断拆成三个观察任务，分别由基于现成视觉语言模型的智能体跟踪夹爪运动、物体状态和物理接触。它汇合各方证据，用实际效果偏离预期的方式来判断进度并诊断失败。推理时，这些信息可交给执行系统恢复任务，摘要报告这一路径无需训练。另一种用法发生在策略训练侧，用每段轨迹带来的进度增量给策略自身的执行片段加权。摘要未说明证据冲突如何解决。

### 方法如何工作

1. 观察执行中的夹爪、物体和接触变化，分别记录动作及其可能产生的效果。
2. 把观测证据与应有的物理效果对照，判断进度在哪一步停住以及出现了何种偏离。
3. 输出失败时刻、类型和恢复切入点，让执行系统据此选择从哪里接续。
4. 用于策略训练时，另外用每段执行带来的进度增量为轨迹片段加权，使训练更重视推进任务的片段。

### 必要术语

- 结构化进度：同时记录失败何时发生、是什么问题以及从哪里继续；在本文中供恢复系统选择介入位置。
- 诊断 F1：综合诊断的查准率和查全率；在本文中用于评价失败诊断。
- 进度增量：执行某段动作前后的估计进展差；在本文中用作该段轨迹的训练权重依据。

## 证据

摘要报告，在 RoboCasa365 上，诊断 F1 相对最强基线最多高 28.5 个点，一个机器人基础模型接入 APE 后无需训练即可获得 70% 的相对成功率提升。在给自身轨迹分段加权的训练实验中，摘要另报仿真和真机成功率分别提升 37% 和 60%，未交代这两项的提升口径。摘要也未列出绝对成功率、基线名称或各失败类别的结果。

## 局限

摘要给出的真机提升对应轨迹加权训练这一用法。我会分别核查免训练恢复的真机证据，以及遮挡或轻微滑动时视频能否支撑接触判断。还需看三个观察视角分别贡献多少，尤其当它们都可能被同一次遮挡误导时。

- **判断**：值得读到结构化进度如何触发恢复，以及失败诊断如何计分。这两处决定诊断分数的改善能否变成执行收益。

## 研究关联

如果估计结果要交给恢复程序，就可以从恢复所需的信息倒推监控器该输出什么。定位到哪个动作之后没产生期望效果，恢复系统才有机会保留已完成的步骤，只重做出错的部分。

### 下一步读哪里

核查三个观察者能看到多少时间范围、系统如何表达预期效果，以及意见冲突时如何决策。看实验时分别追踪诊断、免训练恢复和轨迹加权三组指标，核对基线和各自的仿真或真机环境。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/Agentic Progress Estimation for Robotic Tasks.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.13848v1 Announce Type: new Abstract: Robot foundation models have achieved remarkable progress in robotic manipulation, yet they often do not verify whether their actions produce the intended effects. Agentic harnesses address this by monitoring execution with an external progress estimator and intervening upon failure. However, existing estimators infer progress from the overall appearance of the scene, which makes them unreliable when an action fails, and reduce it to a single scalar that cannot help the harness diagnose when, why, and where to resume. To address these limitations, we propose Agentic Progress Estimation (APE), a novel framework that estimates progress more accurately and extends it to a structured progress state capturing failure timing (When), type (Why), and re-entry point (Where). Our key insight is that accurate progress estimation requires verifying the physical effects of robot motion from multiple specialized perspectives, and deviations from the expected effects provide the diagnosis. Specifically, we introduce three agents, built on off-the-shelf vision-language models (VLMs), that track gripper motion, object states, and physical contact. APE then coordinates these agents and fuses their evidence, grounding both progress and diagnosis rather than merely predicting them from fragmentary observations. In our experiments on RoboCasa365, APE demonstrates significant improvements in failure diagnosis and recovery, such as up to 28.5 points in diagnosis F1 over the strongest baseline and a relative improvement of 70% in the success rate of a recent robot foundation model without any training. Furthermore, we show that APE can even curate a policy's own rollouts for training by weighting each segment with its progress gain, boosting the success rate by 37% in simulation and 60% on a real robot.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13848
- Authors: Minha Lee, Jonghoon Lee, Byungwoo Jeon, Seong Hyeon Park, Jinwoo Shin
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
