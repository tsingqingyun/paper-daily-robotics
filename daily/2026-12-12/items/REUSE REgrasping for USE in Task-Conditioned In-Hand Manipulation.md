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
url: "https://arxiv.org/abs/2612.16579v1"
published: "2026-12-10T11:38:35Z"
age_days: 1
score: 34
created: 2026-12-12
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> REUSE 让机械手拿起工具后，再判断当前握法能否完成指定用途。需要调整时才在手内换握法，最终用工具是否完成任务来检验这一步。

## 问题

同一把锤子可以敲也可以撬，同一支笔也可能笔尖朝外或橡皮朝外。面向任务的抓取通常在拿起前选一次握法，手内重定向通常直接接收目标姿态。两者都跳过了拿起后的判断：当前这个握法是否已经够用，动一下会帮忙还是会破坏原本可用的握法？

### 用一个例子理解

理解用例（非论文实验）：指令是用笔在纸上画线，第三人称画面看得到整只手，腕部画面显示露出手掌的是橡皮端。判断器选择换握，VLA 在手内翻转铅笔。随后尝试画线，用是否真的画出线来检查换握有没有帮上忙。

## 创新点或方法

训练时，仿真器用状态判定规则给握法打标签，再用第三人称和腕部图像微调视觉语言模型，让它判断握法能否用于指定任务。作者从最终使用环节向前串接强化学习教师，覆盖拿起、换握和使用，并把教师的换握行为蒸馏给 VLA。测试时，判断器先决定是否需要换握，需要时再执行该动作。摘要未说明各教师之间传递哪些状态，也未交代蒸馏的监督形式。

### 方法如何工作

1. 用仿真状态给当前握法与指定用途的组合打标签，为判断器提供监督。
2. 让判断器根据指令和两路图像学习是否需要换握，使执行时可以从可见信息做选择。
3. 训练能衔接拿起、换握和使用的教师策略，再把换握行为交给 VLA 学习，使它能执行判断器选中的额外动作。
4. 对当前握法作判断，按需换握，然后实际使用工具，用最终结果同时检验决策和执行。

### 必要术语

- 手内换握：工具留在手中时改变握法；本文用它把当前握法调整到适合指定用途的状态。
- 仿真状态判定规则：利用仿真器已知的姿态等状态给样本打标签；本文用它训练从图像判断握法的模型。
- 理想判断器：利用已知答案选择是否换握的对照；本文用它估计在这套测试条件下，判断环节还有多少改进空间。

## 证据

摘要的数字均来自三种工具的仿真。在教师交付的初始握法上，按锤子、铅笔的顺序，直接使用的成功率为 50.2%、46.7%，一律换握为 50.0%、44.3%，先判断再决定为 99.7%、89.7%，与理想判断器相差至多 1.3 个百分点。去掉腕部视角后，铅笔降到 42.8%。由 VLA 自己执行换握时，后续使用成功率为 97.0%、75.9%。剪刀则适合一律张开，成功率 98.9%，跳过该步为 94.3%。通用多模态模型与专门判断器的测试答题正确率分别为 28.9%、77.1%，这是另一项指标。

## 局限

作者指出锤子总以敲击握法交付，光看指令就能决定是否换握，因此锤子成绩无法检验视觉识别握姿的能力。铅笔的去腕视角结果支持腕部图像在该仿真设置中的作用。我会核查换成更杂的初始握法后，尤其在真机上，判断错误和换握失败分别会造成多少损失。

- **判断**：值得读到初始握法的构造、判断基线和教师交接条件，这些细节能解释锤子与铅笔的高成功率分别来自哪里。

## 研究关联

插入额外动作前，值得先问做多了有什么代价。如果多做一次会破坏已满足使用条件的状态，判断器就可能有用。若额外动作基本无害，剪刀的结果说明固定执行可能更合适，评估时应把它作为基线。

### 下一步读哪里

先看仿真规则如何定义可用握法，再核查直接使用、一律换握和先判断三组是否共享起始状态与后续使用策略。把答题正确率和工具使用成功率分开读，并确认 VLA 接管了流程中的哪一步。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：34
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/REUSE REgrasping for USE in Task-Conditioned In-Hand Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick; in-hand reorientation is given its goal. Neither judges whether the grasp already in the hand fits the instructed use. We study task-conditioned in-hand regrasping: given the use and the current grasp, judge whether the grasp affords the use, and if not, change it in hand. We present REUSE (REgrasping for USE) and a simulated benchmark with three tools. A vision-language model (VLM), fine-tuned on grasp states labeled by simulator predicates, makes the judgment from a third-person and a wrist view; reinforcement-learning teachers, chained backward from the final use, pick, regrasp, and use the tools; and the regrasp is distilled into a vision-language-action (VLA) policy. We test the step by the use that follows it. From grasps that a teacher delivers, using the tool directly succeeds from 50.2% of the hammer and 46.7% of the pencil starts, and always regrasping from 50.0% and 44.3%; judging first raises this to 99.7% and 89.7%, within 1.3 points of an oracle decision. The hammer is always delivered in the strike grasp, so the instruction alone decides; the pencil grasp must be read from the images, and without the wrist view the pencil falls to 42.8%. When the VLA takes the step by itself, the use succeeds from 97.0% and 75.9%. For scissors, whose regrasp is harmless when it is not needed, always opening the jaw is best (98.9% against 94.3% without the step). A general-purpose multimodal model answers 28.9% of the planner's test questions, the planner 77.1%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16579v1
- Authors: Wolin Liang, Yirui Yuan, Chenxu Zhang, Zhoutou Liu, Yang Gao, Zhanpeng Jin
- Published: 2026-12-10T11:38:35Z
- Age days: 1

</details>
