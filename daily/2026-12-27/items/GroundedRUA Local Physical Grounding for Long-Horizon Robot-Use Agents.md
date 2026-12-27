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
url: "https://arxiv.org/abs/2612.41331v1"
published: "2026-12-24T17:53:41Z"
age_days: 2
score: 37
created: 2026-12-27
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> GroundedRUA 给冻结的大模型配上几项局部物理计算，让机器人在行动前检查能否完成动作，行动后检查目标是否真的实现。这样，失败时可以针对没做到的那一步修正，也能避免修复过程中破坏已经完成的工作。

## 问题

移动操作中，底盘停得合适、手臂够得到、夹爪抓得稳，这些条件彼此牵制。已有智能体依靠视觉和控制器状态反复决策，但控制器报告动作结束，物体可能仍在原地。只看当前一步，还可能在调整姿势时弄丢之前抓住的东西。

### 用一个例子理解

理解用例（非论文实验）：机器人要把瓶子送到另一张桌上。夹爪合拢后，局部检查发现抓取仍存疑，模型决定先确认瓶子是否随手抬起，再决定重新抓取还是启动底盘。

## 创新点或方法

作者保留冻结的基础模型，用机载观察和机器人局部状态做确定性计算。行动前检查相互关联的可达条件，行动后诊断手臂停滞并标记抓取是否存疑，跨步骤检查稳定性及已有成果。模型据此决定接下来要补救什么。整个过程无需训练策略、读取仿真器隐藏状态、维护持久世界模型或预写恢复脚本。具体计算公式与反馈格式摘要未说明。

### 方法如何工作

1. 从机载观察和局部状态提取当前物理条件，为动作检查提供可用信息。
2. 在执行前联合判断相关部件能否完成目标，提前发现需要调整的位置或姿态。
3. 执行后检查运动是否停滞、抓取是否可信，让模型知道哪个物理效果尚未得到确认。
4. 选择补救动作时检查稳定性和已有进度，降低修复一步却破坏前一步的风险。

### 必要术语

- 耦合可达性：多个身体部件的约束要同时满足；用于判断当前底盘位置是否允许手臂完成操作。
- 冻结模型：运行过程中不更新模型参数；本文通过额外的物理反馈改变模型决策。
- 特权状态：仿真器知道而真实机器人无法直接读取的信息；本文的局部计算不依赖这些信息。
- Pass@2：两次尝试中至少一次成功的比例；用于衡量允许再试一次时能完成多少任务。

## 证据

据摘要，冻结的 GPT-6.2-Sol 在 BEHAVIOR-1K 全部 100 个任务的 300 个仿真回合中，成功率为 70.7%，平均进度为 0.809。同等推理投入下，成功率领先此前通用智能体 21.0 个百分点。增加一次独立尝试后，Pass@2 为 78.0%，平均进度为 0.872。等推理成本的 20 任务消融中，同时移除动作级物理检查与进度保持后，完成率从 75.0% 降至 30.0%，手臂停滞次数增至三倍，并出现持续导航停滞。

## 局限

联合消融支持这组检查在受测任务中有作用，各项检查分别贡献多少仍需核查。摘要报告框架直接迁移到实体轮式双臂机器人，但没有给出真机成功率，仿真数字不能直接套用。

- **判断**：今天最值得精读的一篇，优先看失败诊断怎样改变下一步决策，以及消融中停滞为何明显增加。

## 研究关联

遇到反复重试时，可以先检查系统能否区分指令执行完毕和物理目标达成。若连抓取是否可靠都没有反馈，继续增加高层推理可能仍会让后续计划建立在错误前提上。

### 下一步读哪里

重点核查可达性计算联合考虑哪些身体部件、抓取存疑的判据，以及不维护持久世界模型时如何记录并保护此前成果。

- **概念**：多模态基础模型 智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：37
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/GroundedRUA Local Physical Grounding for Long-Horizon Robot-Use Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Long-horizon mobile manipulation requires sustaining physical progress across coupled actions. Existing robot-use agents close the loop over vision and controller status, but these signals alone fail to expose coupled feasibility, realized physical effects, or how local repairs disturb prior progress. Rather than perfecting every motion, reliable long-horizon robot use requires grounding this closed loop in physical execution so recovery targets the missing physical effect. We introduce GroundedRUA, which equips a frozen foundation model with lightweight, deterministic physical computation derived solely from onboard observations and local robot state, without policy training, privileged state, persistent world modeling, or scripted recovery. It integrates three composable capabilities: feasibility grounding verifies coupled reachability before acting, deviation diagnosis explains stalled motions and flags uncertain grasps after acting, and progress continuity safeguards stability and prior outcomes across steps. Driven by a single frozen GPT-6.2-Sol model across 300 BEHAVIOR-1K episodes spanning all 100 tasks, GroundedRUA achieves a 70.7% success rate and a 0.809 mean progress score, reaching 78.0% Pass@2 and 0.872 mean progress with a second independent rollout, while outperforming prior generalist robot-use agents by 21.0 percentage points at matched reasoning effort. Controlled ablations at matched inference cost show that removing action-level grounding and progress continuity drops 20-task completion from 75.0% to 30.0% while tripling stalled arm motions and triggering sustained navigation stalls, and the same local framework transfers directly to physical wheeled dual-arm robots.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.41331v1
- Authors: Yuanshuai Li, Yuping Yan, Yunqi Zhao, Jiaqi Cheng, Bingxun Guo, Yaochu Jin
- Published: 2026-12-24T17:53:41Z
- Age days: 2

</details>
