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
url: "https://arxiv.org/abs/2612.39037"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 40
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要）
> SKIM 让机器人每一步只翻看当前任务最需要的几条历史记录。它分别挑选画面、计划、动作反馈和经验，还能学会什么时候应该多看一些、什么时候可以少看。

## 问题

机器人执行长任务时会积累大量相似画面、旧计划和操作反馈。全部送进模型既慢又贵，还可能干扰判断。通用语言智能体常把历史压成摘要，以应对未来各种提问。机器人通常已有明确目标，关键线索可能只藏在少数记录里，反复总结还可能把这些细节改写掉。

### 用一个例子理解

理解用例（非论文实验）：机器人要把用过的餐具收进柜子。历史里有许多相似的台面照片，还有一条反馈表明左侧柜门卡住。下一步准备放碗时，SKIM 选出柜门状态、最近的碗的位置和剩余计划，机器人据此决定尝试右侧柜门。

## 创新点或方法

SKIM 保留原始记录，决策前分别给视觉观察、文字计划、动作反馈和经验记忆打分。每类记录按重要程度选取，直到已选记录的累计分数达到设定的覆盖要求。这样，高分集中时少量记录就够用，分数分散时可以多留一些。基础筛选无需训练，也不改动原有智能体。进一步训练的轻量强化学习策略负责在执行时逐步调整各类阈值，使保留的信息量随任务和操作阶段变化。摘要未说明具体打分公式及强化学习奖励。

### 方法如何工作

1. 把执行历史按信息来源分开，使大量相似画面不会自动挤掉少量动作反馈。
2. 分别估计每条记录对当前决策的重要程度，得到可供选择的分数。
3. 按累计分数覆盖要求保留关键记录，把选出的原始内容交给冻结的智能体。
4. 需要自适应时，让轻量策略逐步调整覆盖阈值，使不同阶段能够使用不同数量的历史信息。

### 必要术语

- 冻结智能体：保持原模型参数不变；SKIM 通过改变它看到的历史来影响决策。
- 累计分数覆盖阈值：已选记录需要覆盖的重要性分数比例；决定每类信息留多少。
- Token：模型处理输入时使用的计量单位；本文用其衡量上下文开销。

## 证据

据摘要，在长程仿真任务中，SKIM 使输入 token 减少 53.0%，延迟降低 24.4%，平均成功率提高 8.3 个百分点。真机平均成功率从 58.3% 升至 71.7%，同时输入 token 减少 73.0%，延迟降低 55.0%。这些结果支持在所测任务上缩短输入可以兼顾效率和成功率。摘要没有给出具体任务集、比较基线名称和各组件的独立结果。

## 局限

我会重点核查低分但不可替代的早期线索会不会被漏掉，以及目标中途改变后能否重新找回旧记录。成功率与输入长度一起改善，也不能直接证明删掉冗余信息就是唯一原因，需要看等长度随机选择和固定阈值对照。

- **判断**：推荐优先读算法和消融部分，尤其值得弄清无需训练的筛选规则已经能解决多少问题，再判断是否值得增加强化学习。

## 研究关联

当任务目标明确、历史记录很多时，可以先把不同来源的信息分开筛选。例如几乎重复的画面可以少留，而一次关键的抓取失败值得保留。这个设计尤其适合底层模型无法重新训练、只能改变输入的系统。

### 下一步读哪里

先查每类记录的评分依据和累计覆盖率算法，再看完整历史、摘要压缩、固定阈值及自适应阈值之间的对照。还应确认延迟统计是否包含筛选本身。

- **概念**：多模态基础模型 智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Selection, Not Compression Adaptive Context Management for Embodied Agents in Lo.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.39037v1 Announce Type: new Abstract: Embodied agents powered by foundation models have become a mainstream paradigm for generalizable robotic manipulation. However, long-horizon manipulation accumulates redundant multimodal context, causing prohibitive token costs, high latency, and degraded task performance. Existing context management methods for LLM agents rely on compression to preserve broad history for open-ended future requests. In contrast, embodied agents execute a fixed physical task requiring only sparse task-critical cues, for which summarization incurs unnecessary latency and information distortion. To this end, we introduce Selective Key Information Management (SKIM), an adaptive framework that constructs compact decision states for frozen embodied agents. Rather than compressing full trajectories, SKIM independently scores visual observations, textual plans, action feedback, and experience memory to select key records via cumulative score coverage thresholds. Beyond a training-free core, a lightweight reinforcement learning policy further adjusts these thresholds at each step across tasks and critical execution stages. Empirically, SKIM reduces input tokens by 53.0% and latency by 24.4% while improving average success rates by 8.3 percentage points on long-horizon simulation tasks, and raises real-world average success from 58.3% to 71.7% with 73.0% fewer input tokens and 55.0% lower latency, demonstrating efficient and scalable long-horizon manipulation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.39037
- Authors: Jiaji Rao, Shengbang Liu, Yixian Zhang, Xinyu Shi, Chang Ge, Yuyang Yan, Yufan Chen, Zhilong Wan, Wenbo Li, Wenhao Tang, Yang Zhao, Gongyue Teng, Feng Gao, Ziyu Xiong, Guanghui Ren, Maoqing Yao, Yu Wang, Wenbo Ding, Chao Yu
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
