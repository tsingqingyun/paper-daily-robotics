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
url: "https://arxiv.org/abs/2612.14378"
published: "Thu, 10 Dec 2026 00:00:00 -0500"
age_days: 0
score: 41
created: 2026-12-11
concepts: ["智能体 Agent", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Dataset as Policy: Generalizing Dexterity through Agentic Composition

> [!summary] 这篇论文到底做了什么（基于摘要）
> Dataset as Policy（DaP）把灵巧手演示切成可以重组的接触动作，由代码智能体按新指令挑选并拼接。执行时用立体视觉和指尖触觉把旧动作适配到新物体，演示未覆盖的部分由智能体补写。

## 问题

模仿学习能学会细致的多指控制，但物体、场景或任务一变，往往还要采集遥操作演示并继续训练。代码智能体能理解新指令，却很难凭空写出依赖多指接触的精细动作。DaP 要解决的是如何把已有演示中的手指运动直接用到新任务上。

### 用一个例子理解

理解用例（非论文实验）：任务是旋开新尺寸的罐盖并将盖子放到托盘。智能体从图里找出捏住、转动、松开的片段，用立体视觉定位盖子，并用指尖触觉辅助贴合盖沿。如果没有合适的搬运片段，就补写从罐口到托盘的移动，输出完整动作程序。

## 创新点或方法

DaP 先按手与物体接触的变化切分演示，再把手部状态兼容的片段连成图。接到指令后，智能体沿图选一条能串起所需动作的路径，用立体视觉和指尖触觉把片段适配到眼前物体，并为缺少片段的环节写动作。主流程无需新演示或策略训练。把验证通过的运行轨迹转成演示、再训练 VLA，是摘要另行报告的用法。

### 方法如何工作

1. 按手和物体的接触变化切开遥操作轨迹，得到可复用的抓握、操作或释放片段。
2. 把手部状态兼容的片段连成图，使不同演示里的动作有机会接续。
3. 根据任务指令在图上找路径，得到覆盖所需接触过程的动作序列。
4. 用立体视觉和指尖触觉适配片段，并由智能体补写缺段，形成新任务的动作程序。

### 必要术语

- 接触片段：按手与物体的接触变化切出的短段演示；DaP 把它作为可重新组合的动作单位。
- 片段图：以动作片段为节点、以手部状态兼容关系为连边的图；智能体在图上查找可以接续的动作序列。

## 证据

据摘要，片段来自公开的 300 小时遥操作数据，使用两只各有 22 个自由度的触觉手。真机测试包括拧开三种未见瓶子的盖子、在闪烁彩光下取放，以及完成数据中未出现的八阶段任务。汇总成功率为 80%，无接触片段的代码智能体为 18%，在同一数据集上微调的 VLA 为 0%。摘要还报告，用验证过的轨迹教会 VLA 一项新任务后，VLA 执行更快，未给出速度差。

## 局限

这组真机结果覆盖了几类新条件，摘要没有给出各任务的试次数和分项成功率。我会核查失败集中在片段衔接、对新物体的适配，还是智能体补写的动作，因为这三处限制会影响它能扩展到哪类新任务。

- **判断**：值得读到接触片段的连接和适配细节，能复用多少演示取决于这两步在真机上有多稳定。

## 研究关联

任务整体没在演示中出现，也可以先检查它需要的抓、转、松等接触动作是否已经出现过。如果片段能可靠衔接和适配，已有数据就能在执行时直接派上用场，组合成功的轨迹还可以积累为下一轮训练数据。

### 下一步读哪里

先查接触变化怎样检测、什么样的手部状态允许两个片段相连，再看视觉和触觉分别在何时修正动作。读实验时核对 80% 的汇总方式，以及回收轨迹训练 VLA 时用了多少已验证演示。

- **概念**：智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：41
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-11/Dataset as Policy Generalizing Dexterity through Agentic Composition.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.14378v1 Announce Type: new Abstract: Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into programs for new tasks. We segment a public 300-hour teleoperation dataset of two 22-DoF tactile hands at changes in hand-object contact into contact snippets, short segments in which a hand grasps, manipulates, or releases an object. Snippets with compatible hand states are linked into a graph, so that motions from different demonstrations can be composed. Given a new instruction, the agent plans a path on this graph, fits each snippet to the object with stereo vision and fingertip touch, and writes the motions that no snippet covers. On a real robot, DaP unscrews the caps of three unseen bottles, picks and places under flashing colored light, and completes an eight-stage task absent from the dataset, without policy training or new demonstrations. Over these tasks, it succeeds in 80% of trials, against 18% for a coding agent without contact snippets and 0% for a VLA model fine-tuned on the same dataset. DaP also turns verified runs into demonstrations that teach a VLA model a new task, which the model then performs faster than DaP.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.14378
- Authors: Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An, Yuxuan Hu, Yuman Gao, Jianfei Yang
- Published: Thu, 10 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
