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
url: "https://arxiv.org/abs/2612.11007v1"
published: "2026-12-07T13:01:45Z"
age_days: 1
score: 38
created: 2026-12-09
concepts: ["智能体 Agent", "机器人学习", "具身智能评测与基准"]
---

# ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

> [!summary] 这篇论文到底做了什么（基于摘要）
> ReEmbody 把旧机器人的演示变成能训练新机器人的数据。它从旧演示提取物体关系、接触和时序，指导智能体为新机器人重做动作，再生成对应的相机画面。

## 问题

已有一台机器人完成任务的录像和动作记录，换到另一台机器人后却很难直接拿来训练。新机器人的手臂和夹爪可能需要换一种抓法，控制接口接收的动作不同，相机看到的画面也变了。ReEmbody 要解决的是如何在没有目标机器人任务演示的情况下，重新得到配对的观测和动作。

### 用一个例子理解

理解用例（非论文实验）：源机器人演示把杯子放进托盘。系统回放，提取先抓杯、再移动、最后释放的接触顺序。目标机器人的夹爪不同，智能体就为它换一个抓法。通过检查后，系统从目标相机视角渲染这次执行，并保存同一时刻的目标控制动作供策略学习。

## 创新点或方法

ReEmbody 先把预定义的任务关系约束绑定到从源演示重建出的具体物体，再回放演示，提取接触发生的对象和时机。语言模型智能体据此编写适配目标机器人的控制器，并根据测得的任务结果和物理反馈修改抓法与运动。通过筛选的执行在目标工作空间模型里渲染，得到与目标动作同步的相机画面，用于微调策略。摘要将控制器生成和渲染描述为训练数据制作环节，部署由微调后的策略完成，具体观测和控制接口未交代。

### 方法如何工作

1. 重建源演示中的物体，把任务族约束绑定到具体物体，以明确哪些关系需要保留。
2. 回放源演示，提取接触和时序证据，为目标控制器提供交互顺序。
3. 让语言模型智能体生成目标抓法与运动，再根据任务和物理反馈反复修改，筛出符合要求的执行。
4. 渲染目标视角，并把画面与目标动作逐时配对，得到用于微调部署策略的数据。

### 必要术语

- 任务族关系约束：为一类任务预先写好的物体关系要求；本文把它们绑定到源演示里的实际物体。
- 机器人本体：机器人的机械构型、执行部件及控制接口；本文在不同本体间重新生成动作。
- 零样本数据迁移：无需为目标机器人采集该任务的演示；本文仍用生成的数据微调策略。

## 证据

摘要报告，两台配置不同的真机上共测了三项任务，迁移数据微调后的策略平均成功率为 78.3%–85.0%，且无需进一步真机训练。RoboTwin 2.0 的 16 个任务与机器人组合上，生成控制器成功率为 67.7%，学得策略为 51.8%，作者的代码生成基线分别为 50.9% 和 33.3%。仿真对比支持整套流程优于该基线。摘要未给出真机对照或重复次数，真机数字说明所测配置上的可行性。

## 局限

作者把适用条件明确为无需采集目标机器人的任务演示，流程仍使用预定义关系约束和目标工作空间模型。换到新任务族时，这两类信息需要多少人工准备值得核查。仿真比较也无法单独确定接触线索、控制器迭代或渲染各自带来了多少收益。

- **判断**：值得读到控制器筛选和数据渲染的细节，因为它们决定了迁移流程需要准备什么，以及策略最终能学到哪些执行方式。

## 研究关联

跨机器人复用数据时，可以先找出任务里必须保持的接触关系与顺序，再让每种机器人自行实现它。这样，即使旧的关节动作无法复用，旧演示仍能为生成新数据提供约束。

### 下一步读哪里

先看关系约束写到什么粒度，同一任务族能否直接复用。再查物理反馈如何接受或拒绝一次执行，以及真机各任务的成功率和失败类型。

- **概念**：智能体 Agent 机器人学习 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/ReEmbody Cross-Embodiment Robot Learning via Zero-Shot Data Transfer.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and its usability across embodiments. We present ReEmbody, a framework for zero-shot cross-embodiment data transfer that converts source demonstrations into real-ready training data without collecting task-specific target demonstrations. To preserve task relations and interaction order across embodiments, ReEmbody binds predefined task-family relation contracts to reconstructed source objects and extracts contact and timing evidence through source replay. These cues guide an LLM agent to develop controllers with target-specific grasps and motions and refine them through measured task and physical feedback. Accepted executions are rendered in a target workspace model, producing synchronized target-camera observations paired with target actions for policy fine-tuning. Across three tasks on two differently configured real robots, policies fine-tuned on the transferred data achieve 78.3-85.0% mean success without further real-world training. Across 16 RoboTwin 2.0 task-body pairs, ReEmbody achieves 67.7% controller success and 51.8% learned-policy success, compared with 50.9% and 33.3% for our RoboTwin code-generation baseline.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.11007v1
- Authors: Yichen Liu, Guodong Lv, Yintianrun Zhang, Quanwei Zhang, Shilong Li, Hongyu Zhang, Kewei Zhang, Zhengzhe Chen, Jiaming Liu, Leixing Wang, Feixiang Ruan, Daquan Zhou
- Published: 2026-12-07T13:01:45Z
- Age days: 1

</details>
