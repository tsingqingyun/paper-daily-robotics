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
url: "https://arxiv.org/abs/2612.10470v1"
published: "2026-12-07T07:01:27Z"
age_days: 1
score: 33
created: 2026-12-09
concepts: ["多模态基础模型", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> RoboCodeVerse 让代码模型写出带活动部件的物体，再用物理仿真检验它能不能操作，并反馈给模型修订。通过验证的资产还能直接用于生成抓取标签和机器人示教。

## 问题

在仿真里训练开门、拉抽屉等技能，需要大量能正常运动的物体。物体外观看起来合理，仍可能在仿真中因为部件碰撞或关节异常而无法操作。资产稀少也限制了训练时能见到的形状、部件位置和运动方式。

### 用一个例子理解

理解用例（非论文实验）。输入是生成一批侧拉抽屉柜的要求。代码写出柜体、抽屉和滑动关节。仿真测试发现抽屉拉到一半会卡住，模型依据反馈调整程序。通过测试的资产随后用于生成抓取标签和开抽屉示教，供策略训练。

## 创新点或方法

代码模型把每个资产写成程序，仿真器测试它的可操作性，并把量化反馈用于迭代修订。程序给出部件与关节信息，因此相同资产可派生两种训练数据：用仿真标注的抓取和部件运动训练点云策略，或用程序定义的关节和任务区域，经 MimicGen 生成示教以微调 π₀.₅。部署时由训练好的策略根据观测输出动作。摘要未说明资产验收阈值或反馈如何交给代码模型。

### 方法如何工作

1. 将部件和关节写进资产程序，使物体可以被仿真加载，也能读取内部结构。
2. 用仿真检查活动部件能否操作，将量化反馈交给代码模型修订，再验证修订结果。
3. 从通过验证的资产生成抓取和运动标签，或合成操作示教，用于训练对应的机器人策略。

### 必要术语

- 关节资产：带可动部件及其运动约束的三维物体；本文把这些结构写进程序并检验其可操作性。
- 点云策略：根据三维采样点决定如何操作的策略；本文用仿真抓取和部件运动标签训练它。
- MimicGen：扩充机器人操作示教的数据生成方法；本文以程序定义的关节和任务区域辅助生成微调数据。

## 证据

摘要报告，移除生成循环中的仿真器后，资产验证通过率由 51.0% 降至 7.5%。资产从 10 增至 10,000 个时，点云策略在留出的 RoboCasa 固定装置上由 20.5% 升至 58.1%，在 PartNet-Mobility 物体上由 3.1% 升至 50.6%。π₀.₅ 每任务资产由 10 增至 100 个时，成功率由 15.8% 升至 45.4%。作者还报告在匹配训练预算下，策略达到或超过既有资产库训练的策略，并报告了零样本真机迁移，摘要未给真机任务数、试验次数或成功率。

## 局限

作者报告的移除仿真器实验直接检验的是资产验证通过率。对策略收益，仍需核查资产规模对比是否控制了示教总量和物体变化范围。真机结果的适用范围也需要任务清单和重复试验来界定。

- **判断**：值得先读资产验收规则和规模对照，因为它们决定能否复用这套数据生成流程，也决定如何解释策略增益。

## 研究关联

如果生成资产时就能保留关节、可动部件和任务区域，同一批物体就能重复生成多种监督信号。扩库时可以一起检查新增物体能否被操作，以及它们能否带来新的训练覆盖。

### 下一步读哪里

先查通过验证需要满足哪些运动和接触条件，以及反馈能否指出失败部位。再看扩库实验各组的训练步数和示教量、测试物体如何留出，以及真机试验覆盖了哪些资产和任务。

- **概念**：多模态基础模型 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/RoboCodeVerse Scaling Sim-Verified Articulated Assets as Code for Robot Manipula.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robots can learn manipulation in simulation, but articulated assets suitable for robotic interaction remain scarce. We present RoboCodeVerse, which generates simulation-ready articulated assets through 3D coding. A coding model writes each asset as a program, while a physics simulator verifies its operability and provides quantitative feedback for iterative refinement. Removing the simulator from the generation loop reduces the asset verification rate from 51.0% to 7.5%. Because each asset is a program with known parts and joints, it also provides supervision for robot learning. First, we train point-cloud manipulation policies using simulator-labeled grasps and part motions. As the asset library scales from 10 to 10,000 objects, success rates increase from 20.5% to 58.1% on held-out RoboCasa fixtures and from 3.1% to 50.6% on PartNet-Mobility objects. Under matched training budgets, policies trained on our assets match or outperform those trained on existing asset libraries and transfer zero-shot to a real robot. Second, we use the program-defined articulation and task regions to generate demonstrations with MimicGen for fine-tuning the vision-language-action model $π_{0.5}$. Its success rate increases from 15.8% to 45.4% as the number of generated assets per task grows from 10 to 100. Across both settings, scaling the number of simulation-verified assets improves robot manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.10470v1
- Authors: Ziyao Zeng, Xinlei Yu, Yipeng Gao, Zeqing Wang, Xiatao Sun, Hao Wang, Shenyuan Gao, Ziyu Guo, Yuan Tian, Zihan Wang, Fengyu Yang, Renrui Zhang, Yunhao Ge, Heather Culbertson, Daniel Rakita
- Published: 2026-12-07T07:01:27Z
- Age days: 1

</details>
