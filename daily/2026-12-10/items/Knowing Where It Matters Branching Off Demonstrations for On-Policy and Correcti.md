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
url: "https://arxiv.org/abs/2612.13296v1"
published: "2026-12-08T14:41:49Z"
age_days: 1
score: 33
created: 2026-12-10
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training

> [!summary] 这篇论文到底做了什么（基于摘要）
> ADAPT 想找出失败过程里哪些动作真正值得改。它从同一个状态试多个动作，用后续任务的成功率来决定该偏好哪个动作。

## 问题

模仿学习的机器人策略可能在很早的一步轻微偏离示范，后来来到训练时少见的位置，最后才失败。若把整条失败轨迹上的动作全当负例，就会连本来合理的动作一起惩罚，也说不清该在哪一步纠正。

### 用一个例子理解

理解用例（非论文实验）：夹爪在拔插头前已经偏到一侧。把这个偏离状态作为共同起点，分别试直接拉、策略采样的另一个动作，以及朝示范动作插值得到的动作。让策略继续完成拆卸，用各分支的成功频率产出同一状态下的动作偏好。

## 创新点或方法

ADAPT 在后训练时以成功示范为主线，同时选取主线上的状态和策略自己偏离后到达的状态。从每个分支状态采样多个动作，并把各动作朝对应或最近示范动作插值，增加可比较的纠正选项。每个候选都从同一状态起步，第一步之后继续由策略执行，最后用成功率排出动作偏好。若候选都达不到门槛，方法尝试一段短路径接回最近示范状态，只有策略从那里能可靠做完时才采用这条纠正信号。摘要未说明部署推理是否需要额外搜索。

### 方法如何工作

1. 用成功示范确定主线，并从示范内外选出需判断的状态，覆盖正常执行和偏离后的情形。
2. 在同一状态采样策略动作，再用示范动作插值生成纠正候选，扩大可比较的动作集合。
3. 固定分支起点，替换首步并让策略续跑，以最终成功率构成动作级偏好。
4. 若候选普遍失败，则尝试回接示范，只保留接回后能可靠完成任务的纠正信号。

### 必要术语

- 续跑（rollout）：执行策略直到得到任务结果，在这里用来评估某个首步动作的后果。
- 动作级偏好：在同一状态下比较哪个动作更值得选，用来给后训练提供局部监督。
- 插值：在两个动作表示之间取中间值，在这里生成向示范动作靠近的纠正候选。

## 证据

摘要报告 ADAPT 在基准测试上优于先进的后训练基线，并给出真实场景的电子废弃物拆解实验。摘要没有列出基准名称、对照方法、最终评价指标的具体定义或提升幅度。方法内部用继续执行的成功率来比较动作，摘要未说明这与基准或真机表格中的指标如何对应。现有描述支持作者在基准和一个真实应用中观察到收益。

## 局限

同一状态下替换首步动作，能比较该动作对当前后续策略的影响。换一个后续策略，优劣顺序可能改变。我会核查状态复位和重复试验需要多少成本，以及离示范较远时，最近示范状态能否通过短路径到达。真机证据具体来自拆解场景。

- **判断**：值得细读偏离状态的选取和回接判定，它们决定后训练能否覆盖真正容易失败的决策点。

## 研究关联

当失败经常在后半段才显现，可以把监督问题改成“刚才那一步换个动作，后面还能做成吗？”如果训练环境能从同一状态反复起步，这比给整条轨迹贴标签更能定位该在哪一步介入。

### 下一步读哪里

查分支状态的挑选规则、最近示范状态的距离定义，以及每个候选续跑几次。再看候选都失败时短路径如何构造和验证，真机拆解的对照是否匹配额外试验预算。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/Knowing Where It Matters Branching Off Demonstrations for On-Policy and Correcti.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment. Failures during task execution can originate from subtle deviations in seemingly reasonable earlier actions, driving the policy beyond the coverage of its training demonstrations and into unfamiliar states. Existing post-training methods typically rely on trajectory-level correction, treating all actions in failed rollouts as negative and potentially penalizing valid actions without distinguishing them from the decisions responsible for failure. We introduce ADAPT (Action-level Demonstration-Anchored Preference Tree), a framework that provides fine-grained action-level preference supervision without human intervention. ADAPT uses a successful demonstration as the trunk of a tree, branching at decision points along the demonstration and at selected states reached when the policy deviates from it. At each branch state, the policy samples alternative actions to form sibling branches. For each sampled action, ADAPT also generates a corrective branch by interpolating the action toward the reference action at the corresponding trunk state, or the nearest demonstration state when the policy has deviated from the trunk. This provides a path back toward the validated demonstration. Each candidate is evaluated using policy rollouts initialized from the same state, with the observed success rate serving as a clear reward for action-level preference comparisons. When no candidate achieves sufficient success, ADAPT constructs a short bridge back to the nearest demonstration state and uses it as a correction signal only if the policy can reliably complete the remaining task from that state. Experiments on benchmarks demonstrate that ADAPT outperforms state-of-the-art post-training baselines, while real-world e-waste disassembly experiments further validate its effectiveness.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13296v1
- Authors: Sibo Tian, Chang Liu, Minghui Zheng, Xiao Liang
- Published: 2026-12-08T14:41:49Z
- Age days: 1

</details>
