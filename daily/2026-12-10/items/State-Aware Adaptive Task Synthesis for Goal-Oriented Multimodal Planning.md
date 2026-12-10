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
url: "https://arxiv.org/abs/2612.12715v1"
published: "2026-12-08T08:19:32Z"
age_days: 1
score: 35
created: 2026-12-10
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "Sim2Real", "具身智能评测与基准"]
---

# State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning

> [!summary] 这篇论文到底做了什么（基于摘要）
> STAMP 让出题器跟着规划器的能力变化调整训练任务，优先给它可做、接近当前能力边界、又能练到状态理解的题。规划器用这些题学习推理、动作和状态变化，然后出题器按更新后的表现再次调整。

## 问题

目标导向多模态规划要判断当前状态经过哪些动作能变成目标状态，线索可以来自视频、图像或文本。昂贵的仿真有现实迁移差距，固定标注视频又无法跟着规划器的弱点更新。即使能合成更多题，题目太简单、不可行或难在别处，也可能练不到需要补的状态判断。

### 用一个例子理解

理解用例（非论文实验）。输入是一张积木初始图和一张目标图，被压住的红块需要移到右侧。规划器若反复跳过上方的蓝块，出题器就增加需要先识别遮挡、又能用少量动作解决的题。训练时写出移走蓝块后红块才可取，最后输出从初态到目标的动作计划。

## 创新点或方法

STAMP 把无针对性地生成训练题改成两个阶段交替。先用难度锚定奖励偏向可行、接近当前能力的题，再用状态感知奖励找出难点与世界状态理解有关的题，据此更新出题器的任务分布。随后从这个分布抽题，用 Thought-Action-State 格式训练规划器，显式表示为什么选动作以及动作会怎样改变状态。更新后的规划器又影响下一批题的分布。摘要只说明训练循环，未交代奖励如何计算、任务如何验真，也未说明推理时是否需要出题器或外部验证。

### 方法如何工作

1. 用当前规划器评估候选任务，形成出题器调整分布所需的能力信号。
2. 用难度和状态理解两种奖励调整分布，提高可行且切中当前弱点的任务比例。
3. 从新分布抽题，把动作理由、选定动作和状态变化写进规划器的训练样本。
4. 用更新后的规划器重新评估任务，使下一轮抽样跟上能力变化。

### 必要术语

- 难度锚定奖励：偏向可行且接近当前能力的任务，在 STAMP 中避免训练题偏离合适难度。
- 状态感知奖励：偏向困难源于世界状态理解的任务，在 STAMP 中让选题针对这种弱点。
- Thought-Action-State：把动作推理、动作和后续状态显式串起来的训练格式。

## 证据

摘要报告在五个数据集上评测，覆盖基于视频的目标规划、视觉解谜和具身机器人操作。规划器未直接在标注的基准视频上训练，作者报告其持续优于无针对性的任务合成，与强基线相比表现相当或更好，并报告了组件和交替迭代的消融。摘要未列数据集名、指标、分数、逐项对照或机器人评测属于仿真还是真机，因此只能判断所报告的比较方向。

## 局限

我会核查状态感知奖励怎样识别失败原因，以及消融是否控制合成题量、训练算力和任务多样性。摘要报告了消融结论，缺少具体设置与效果量，也无法据此判断具身操作结果能否延伸到真机。

- **判断**：值得先读奖励定义和等预算消融，因为论文最值得验证的判断是出题器能找准规划器当前欠缺的状态判断能力。

## 研究关联

合成数据可以围绕失败原因更新。规划器把被挡住的对象当成可直接操作时，新题就应迫使它判断空间关系和动作后果。能否借鉴取决于训练系统能否可靠区分状态误读、任务不可行和其他执行困难。

### 下一步读哪里

先看难度与状态感知奖励的输入和评分，再查合成任务可行性如何验证。实验上找固定题量和训练预算的对照，核对五个数据集的计分方式，以及具身操作是否真正执行了输出计划。

- **概念**：多模态基础模型 智能体 Agent 世界模型 Sim2Real 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and actions are represented as video, images or text. However, continuously improving such planners remains challenging: existing approaches rely on either costly simulation environments that suffer from sim-to-real gaps or fixed annotated video datasets that cannot adapt to a planner's evolving weaknesses. We propose STAMP, a two-stage proposer-planner co-evolution framework that adaptively synthesizes training tasks to address these limitations. In Stage 1, we optimize the proposer's task distribution using two complementary rewards: a difficulty-anchor reward that prioritizes feasible tasks near the planner's current capability, and a state-aware reward that identifies tasks whose difficulty stems from insufficient understanding of the underlying world state. In Stage 2, we sample targeted tasks from the adapted distribution and train the planner using a Thought-Action-State format that explicitly models action reasoning and state transitions. By alternating these stages, STAMP progressively adapts its training distribution to the planner's evolving capabilities. We evaluate STAMP on five datasets spanning three domains: video-based goal-oriented planning, visual puzzle solving, and embodied robot manipulation. Without directly training the planner on annotated benchmark videos, STAMP consistently outperforms untargeted task synthesis and achieves competitive or superior performance against strong baselines. Ablation studies further demonstrate the contributions of the proposed components and the benefits of iterative co-evolution. These results establish adaptive, state-aware task synthesis as a promising direction for continually improving multimodal planning beyond fixed annotated training datasets.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.12715v1
- Authors: Barry Menglong Yao, Zaishuo Xia, Dechen Gao, Gang Cheng, Lifu Huang
- Published: 2026-12-08T08:19:32Z
- Age days: 1

</details>
