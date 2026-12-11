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
url: "https://arxiv.org/abs/2607.26579"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 38
created: 2026-12-11
concepts: ["世界模型", "Sim2Real", "具身智能评测与基准"]
---

# ContactFlow: A video action conditioning that transfers across embodiments

> [!summary] 这篇论文到底做了什么（基于摘要）
> ContactFlow 用随时间移动的三维接触点告诉视频世界模型接下来会发生什么操作。人手和机器人只要能用相同方式作用于物体，就可以用同一种输入描述这段动作。

## 问题

视频世界模型要根据起始观测和动作预测场景接下来如何变化。若动作输入是某款机器人的关节指令、姿态或运动学参数，模型也得理解执行者特有的控制方式。人手、平行夹爪和其他机器人即使做的是同一件事，其动作输入也可能很难对应，训练到的动态规律因此不易搬到另一种执行者上。

### 用一个例子理解

理解用例（非论文实验）。输入是一只放在桌上的盒子和一条候选接触轨迹，接触点从盒子侧边开始，随后向前移动。视频模型根据起始画面和这条轨迹预测盒子会怎样移动。若机器人要照此推盒子，还需要检查自己的夹爪能否抵达并维持该接触。

## 创新点或方法

ContactFlow 把动作写成执行者与环境之间的三维接触点轨迹，保留接触发生在哪里以及接下来怎么移动。视频模型训练时用初始观测和这种动作表示学习预测未来场景。推理时也要提供接触轨迹，使模型能针对候选操作预测结果。作者称推理时可以获得这种表示，并在仿真到真实迁移与动作选择上做了验证。摘要未说明接触轨迹如何提取、预测或生成。

### 方法如何工作

1. 把操作表示为随时间变化的三维接触点，使不同执行者的动作能按同一格式输入模型。
2. 在训练中用初始观测和接触轨迹预测未来场景，学习接触移动与场景变化的对应关系。
3. 推理时为待评估的操作提供接触轨迹，输出相应的未来画面。摘要只说明这种表示在推理时可获得，未展开获取过程。

### 必要术语

- 动作条件：告诉预测模型接下来要施加什么动作的输入；在本文中由三维接触点轨迹提供。
- 跨本体：在不同身体构造或控制方式的执行者之间迁移；在本文中用未见机器人检验共享接触表示的效果。
- 零样本迁移：直接在未见测试对象上使用训练好的模型；在本文中用于衡量对未见执行者的预测表现。

## 证据

摘要报告，作者发布 ContactFlow-335K 数据集和跨本体基准。按作者描述，用 ContactFlow 条件化的视频世界模型在该基准的零样本设置中优于公开发表的世界模型。仅用人类和仿真数据训练时，对未见机器人的迁移也优于用真机数据训练、按执行者自身动作描述来条件化的方法。摘要未给任务明细、指标名称、基线名称、差距数值或真机动作选择的具体结果。

## 局限

摘要报告的是所测设置下的跨本体迁移。我会核查，当相近的接触轨迹对应不同施力、摩擦或夹持方式时，模型能否预测不同后果，以及真实部署时获得的轨迹质量与基准中使用的是否相近。摘要未说明对照是否控制了模型与训练数据的其余差异。

- **判断**：值得读到推理时接触轨迹的来源和跨本体基准的切分。前者决定这套接口能否接上真实系统，后者决定迁移结果能推广多远。

## 研究关联

如果预测的重点是物体如何响应，训练数据可以按执行者怎样接触和带动物体来对齐。这样就能先用共享的动作表示预测结果，再单独检查目标机器人的运动能力能否实现候选接触轨迹。

### 下一步读哪里

先核查三维接触如何获得、在时间上怎样对齐，以及推理时用什么信息提供候选接触。再看零样本测试到底留出了哪些机器人、任务或场景，并区分视频预测质量与候选动作选择的成功标准。

- **概念**：世界模型 Sim2Real 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/ContactFlow A video action conditioning that transfers across embodiments.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2607.26579v2 Announce Type: replace Abstract: We propose ContactFlow, an embodiment-agnostic action representation for video world models that encodes manipulation through the spatiotemporal trajectories of 3D contact points between an actor and the environment. We introduce the ContactFlow-335K dataset and a cross-embodiment benchmark, where a ContactFlow-conditioned video world model outperforms published world models zero-shot. Existing approaches condition on embodiment-specific actions, poses, or kinematics, tying the learned dynamics to a particular actor or control space. ContactFlow captures where contact occurs and how it moves over time, which determines how actions affect the environment, providing a common interface across different embodiments. We condition a video world model on ContactFlow to predict future scene evolution from an initial observation. Leveraging human and simulated data alone, the model transfers to unseen robots better than actor-centric conditioning trained with real-robot data. ContactFlow can also be obtained at inference time, which we validate for sim-to-real transfer and action selection.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2607.26579
- Authors: Sami Azirar, Enrico Pallotta, Jan Nogga, J\"urgen Gall, Sven Behnke, Hermann Blum
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
