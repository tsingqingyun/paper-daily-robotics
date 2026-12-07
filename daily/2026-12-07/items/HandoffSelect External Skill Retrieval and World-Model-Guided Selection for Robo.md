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
url: "https://arxiv.org/abs/2612.05107v1"
published: "2026-12-03T06:55:53Z"
age_days: 3
score: 29
created: 2026-12-07
concepts: ["智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> HandoffSelect 在技能库缺能力时从网上补技能，在库里有多个候选时则先预演再选。它比较的是各候选执行后给下一项技能留下的场景，例如盖子会不会挡住接下来的放置动作。

## 问题

机械臂把长任务拆成抓取、搬运、放置等技能后，会遇到两种不同的选择。库里可能根本缺某项能力，也可能同时有好几项技能都能完成当前小目标。光看技能说明或当前步骤成功与否，判断不了技能切换时的场景。鸡蛋即使抓稳了，机械臂在移动中碰动盒盖，后续放置仍可能受阻。

### 用一个例子理解

理解用例（非论文实验）。要把杯子送进柜子，输入是半开的柜门和两种可用搬运技能。预演中，直移会把门带向柜内，绕开门边的路线会给放置留下空间。选择器据此输出绕行技能，接下来仍由放置技能完成入柜。

## 创新点或方法

从外部补技能能解决能力缺口，但技能库扩大后，仅凭技能名称或效果描述很难判断当前该用哪个。HandoffSelect 的外层智能体回看执行历史，发现缺口时检索、适配并测试外部技能。内层智能体执行任务时读取候选技能说明，让动作条件世界模型按各候选动作生成视频预览，再比较预期交接状态。这个选择发生在运行时。摘要另报一个对盒盖接触做专门预测的 RoboJEPA 预测头实验，其训练细节以及它与在线选技能模块的关系未说明。

### 方法如何工作

1. 回看执行历史，区分当前缺的是一种能力，还是需要在现有技能中做选择。
2. 出现能力缺口时，检索、适配并测试外部技能，为技能库补上候选。
3. 读取同类候选的说明，按各候选拟执行的动作生成视频预览，预测场景会怎样变化。
4. 比较预览中的交接状态，挑选能给下一项技能留下更合适条件的候选。

### 必要术语

- 交接状态：当前动作结束时留给下一动作的场景；在本文中它是比较技能的依据。
- 动作条件世界模型：根据场景和拟执行的动作预测后续变化；在本文中它生成不同候选的视频预览。
- 预测头：把模型内部信息转成某种具体预测的模块；在本文的独立评估中它用于预警盒盖接触。

## 证据

摘要报告，在线用世界模型选技能时，在 10 个模拟 RoboDojo 鸡蛋盒布局上平均得 60.5 分。摘要未给满分、分数构成或对照得分。另一项独立评估中，专门预测盒盖接触后，盖子移动前出现预警的窗口由 15/20 增至 18/20，平均精度由 0.141 升至 0.188，背景误报率也从 24.5% 升至 28.8%。这说明该预测评估里更常提前报出风险，同时增加了误报。它能否解释在线任务得分，仍需看两项实验之间的对照。

## 局限

整任务分数来自仿真，真机上能否用视频预演可靠地区分细小接触仍待核查。预警实验已经看到误报增加，我会查这些误报会不会让选择器放弃原本可用的技能。

- **判断**：值得读到交接状态的比较规则和在线对照，60.5 分本身还不足以判断预演替选技能带来了多大收益。

## 研究关联

设计可组合技能时，可以把下一项技能需要的条件纳入当前选择。尤其当候选都能完成眼前目标、却会给障碍物或物体姿态带来不同变化时，比较交接状态比只检查局部成功更贴近整条任务。

### 下一步读哪里

先查技能说明怎样变成世界模型可预演的动作，再看交接状态由谁打分。实验部分应核对布局级评分、关闭在线预演后的对照，以及专门预测头是否参与得到 60.5 分的系统。

- **概念**：智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：29
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/HandoffSelect External Skill Retrieval and World-Model-Guided Selection for Robo.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of competing skills from memory and uses an action-conditioned world model to generate video previews of their proposed actions. It compares the states these actions would leave for the next skill. In egg placement, for example, the arm can grasp the egg securely and still strike the holder lid as it moves. The agent can inspect the previews for this risk before selecting a skill. With online world-model selection, HandoffSelect averaged 60.5 points across ten simulated RoboDojo egg-holder layouts. In a separate evaluation, specializing a RoboJEPA-based prediction head for lid contact increased the number of windows with warnings before lid motion from 15/20 to 18/20. Average precision rose from 0.141 to 0.188, while the background false-alarm rate rose from 24.5% to 28.8%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05107v1
- Authors: Haoyuan Hu
- Published: 2026-12-03T06:55:53Z
- Age days: 3

</details>
