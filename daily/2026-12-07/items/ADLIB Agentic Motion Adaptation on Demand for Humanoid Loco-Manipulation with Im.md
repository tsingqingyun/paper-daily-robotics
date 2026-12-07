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
url: "https://arxiv.org/abs/2612.05833v1"
published: "2026-12-03T14:45:34Z"
age_days: 3
score: 28
created: 2026-12-07
concepts: ["多模态基础模型", "智能体 Agent", "世界模型"]
---

# ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors

> [!summary] 这篇论文到底做了什么（基于摘要）
> ADLIB 让人形机器人在任务执行中快速修改手头的动作。一个快速模型跟着场景变化反复改动作，只有在当前动作无法继续适配时，才请较慢的语言智能体重新选动作。

## 问题

在人附近走动和操作物体时，目标可能在动作执行中移动。小变化通常只需要修正正在执行的动作，场景变化更大时才需要换做法。预先写好的程序难以覆盖这些变化，而每一步都调用语言模型又要反复等推理。系统需要在执行中判断，手头的动作是否还有可用的改法。

### 用一个例子理解

理解用例（非论文实验）。机器人准备把空杯放进托盘，相机看到托盘在台面上滑动。LA 选定放杯动作，DM 根据新位置修正动作并继续跟踪。若托盘被完全移走，DM 判定原动作无处执行，LA 再从库中选择暂放到台面的动作。输出先是修订后的放置动作，必要时才是新的动作选择。

## 创新点或方法

语言智能体 LA 从动作库挑选当前要做的动作。快速决策模型 DM 是一个非生成式视觉语言模型，它根据机载 RGB-D 感知把所选动作改到适合当前场景，并在场景继续变化时重新修改。只要还能找到适配方式，它就直接继续执行。找不到时才让 LA 重新考虑。摘要称无需针对任务训练，描述的是执行时如何分工。动作库如何构建、DM 能编辑哪些量、以及如何判定无法适配，摘要均未说明。

### 方法如何工作

1. LA 从动作库选出当前动作，为快速模型划定接下来要完成的目标。
2. DM 结合机载 RGB-D 看到的场景修改动作，使它适合当下的执行条件。
3. 场景变化时，DM 再次检查并修改同一个动作，使执行能随变化继续。
4. 只有当前动作找不到可行的修改时，DM 才请求 LA 重新选动作。

### 必要术语

- 人形移动操作：用全身移动把身体带到能操作物体的位置，再完成操作；三项真机展示覆盖了不同的移动和操作组合。
- 非生成式视觉语言模型：直接给出判断或预测的视觉语言模型；ADLIB 用它做快速动作适配。
- 按需推理：由执行状态触发高层决策；这里的触发条件是当前动作无法继续适配。

## 证据

摘要在 15 个仿真任务上报告，任务涵盖移动目标、多步策略和快速动态，ADLIB 的回合成功率为 80.7%，两个近期智能体策略的最高值为 36.7%。摘要所述消融把大部分优势归于执行期间的反复修订，同时显示修订无效时重新选动作仍有用。真机展示包括抓取绳上摆动的香蕉、钻桌取玩具和把瓶子放到人托着的盘里。摘要未给真机重复次数、成功率或对照，因此真机部分支持这些动作可执行，定量对比来自仿真。

## 局限

我的待核查问题是，DM 判定还能适配的依据是什么。误判为可行会让机器人继续执行已经不合适的动作，过早放弃则会增加等待。仿真消融对分工的作用提供了证据，真机展示无法量化这两类误判的频率或代价。

- **判断**：值得读到 DM 请求重规划的判据及对应消融，因为这个判据决定了快慢两层能否真正配合。

## 研究关联

可以把是否调用高层推理设计成执行过程中的一个决策。如果许多扰动在当前动作内部就能消化，快速适配就能承担日常调整，高层只需处理动作本身需要变化的情形。是否值得用这套分工，取决于系统能否及时识别当前动作已无可行的改法。

### 下一步读哪里

先看动作库里一个动作的表示，以及 DM 改动的范围。再核查它请求 LA 的条件、感知到修订的延迟，以及消融如何分别关闭连续修订和重新选动作。真机部分重点核查是否有重复测试和失败记录。

- **概念**：多模态基础模型 智能体 Agent 世界模型
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/ADLIB Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Im.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment of the running motion. We present ADLIB, a humanoid loco-manipulation system with on-demand reasoning. A language agent (LA) decides what by choosing a motion from a library. A fast decision model (DM), a non-generative vision-language model, decides how and when: it edits the motion to fit the scene, silently re-edits it as the scene changes, and asks the LA to rethink only when no fit remains. ADLIB needs only onboard RGB-D perception and no task-specific training. On 15 simulated tasks with moving targets, multi-step strategies, and fast dynamics, ADLIB succeeds in 80.7% of the episodes, whereas two recent agentic policies reach at most 36.7%. Ablations show that silent re-editing accounts for most of this advantage and that rethinking is still required when no edit suffices. On a real humanoid, ADLIB snatches a banana off a swinging string, crawls under a table to fetch a toy, and sets a bottle on a plate that a person holds out.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05833v1
- Authors: Wontaek Kim, Daesol Cho, Jeongeun Park, Minjung Kim, Chan Lee, Jennifer G. Kim, Sehoon Ha
- Published: 2026-12-03T14:45:34Z
- Age days: 3

</details>
