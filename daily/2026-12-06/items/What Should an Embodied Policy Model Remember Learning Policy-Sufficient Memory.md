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
url: "https://arxiv.org/abs/2612.05151v1"
published: "2026-12-03T07:27:49Z"
age_days: 2
score: 33
created: 2026-12-06
concepts: ["多模态基础模型", "机器人学习", "具身智能评测与基准"]
---

# What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人眼前看到的画面可能一样，但过去做过什么会改变下一步该做什么。PSM 让策略自己学会把这些有用的历史写进固定数量的记忆槽，再用它们预测动作。

## 问题

机械臂可能需要记住遮挡前的物体变化、一次失败尝试或已经完成的子任务。短历史会丢掉早发生的事件，固定动作块和检索旧片段也没有直接解决怎样在线维护一份固定容量、专供动作预测使用的状态。

### 用一个例子理解

理解用例（非论文实验）｜机械臂依次检查两个不透明盒子，盖上后两者外观相同。开盖时看到的内容可被压入记忆槽，合盖后策略结合当前画面与槽里的信息，输出把标签贴到装有零件的那个盒子上的动作。

## 创新点或方法

PSM 用可学习的事件查询从多模态特征中提取事件表示，再把它们匹配到固定数量的记忆槽。每个槽通过可学习的混合权重决定保留、写入、累积或遗忘，且有可学习的空记忆状态作为参照。训练时记忆和策略一起按常规机器人学习目标优化，无需给事件打记忆标签。推理时随新观测更新槽，再让动作预测读取记忆，无需检索外部轨迹库。

### 方法如何工作

1. 编码当前多模态输入，用事件查询挑出候选事件表示，减少直接保留全部观测的需要。
2. 把事件表示匹配到记忆槽，确定每个候选事件要影响哪部分历史状态。
3. 混合保留、写入、累积和遗忘操作，得到大小固定的新记忆状态。
4. 用新记忆辅助预测动作。训练时用常规目标共同调整策略与记忆，推理时按观测继续滚动更新。

### 必要术语

- 非马尔可夫控制：仅凭当前观测不足以选动作；本文用记忆补上过去发生过的信息。
- 事件查询：从编码后的输入里提取候选事件的可学习参数；本文用它筛出可送进记忆的内容。
- 记忆槽：固定大小的可更新存储位置；本文在其中保留、写入、累积或遗忘事件信息。

## 证据

摘要报告，RMBench 总平均成功率中，Diffusion Policy 加入 PSM 后从 5.8% 升到 26.6%，Mem-0 从 39.2% 升到 48.2%。Mem-0+PSM 的总平均在参评方法中最高，并在 9 项任务中的 6 项上最好。真机平均成功率从 19.2% 升到 27.5%。摘要未交代 RMBench 的具体执行环境、真机对比策略和任务、试验次数或波动。结果支持 PSM 在所测配置中有用。

## 局限

固定槽容量控制了推理时记忆状态的大小，记得多远仍要实测。总平均涨幅也无法单独归因于事件查询、槽匹配或某种更新操作。我会分别查看基准与真机上的失败案例，尤其是多个事件争用同一槽时会丢掉什么。

- **判断**：值得读到记忆更新公式和消融结果，因为成功率能回答加上 PSM 有没有帮助，组件对照才能回答它为什么有帮助。

## 研究关联

当同一画面可能对应不同正确动作时，可以用动作预测来训练记忆的取舍。例如让模型压缩过去是否完成过某一步，而无需先给训练集逐帧标注值得记忆的事件。

### 下一步读哪里

先查事件怎样匹配到槽、查询数量和槽容量如何设定，以及训练时如何让较早的记忆更新收到较晚的动作学习信号。再查真机对照、容量消融和长间隔任务是否能区分记忆设计的作用与新增参数的作用。

- **概念**：多模态基础模型 机器人学习 具身智能评测与基准
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/What Should an Embodied Policy Model Remember Learning Policy-Sufficient Memory.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robotic manipulation often requires acting on information no longer visible in the current observation, such as object-state changes, failed attempts, or completed subtasks. Existing policies approximate this dependence with short histories, fixed action chunks, or retrieved episodes, but do not directly learn a fixed-capacity online state optimized for action prediction. We propose Policy-Sufficient Memory (PSM), a jointly trainable module that treats memory as a compact policy-conditioning state rather than a full-history cache. PSM uses learnable event queries to extract event tokens from multimodal encoder features, matches them to fixed-size memory slots, and updates each slot with a learned mixture of keep, write, accumulate, and forget operators anchored by a learnable empty-memory state. The key advantage is that PSM lets the policy learn what to remember and how to update memory from the standard robot-learning objective itself, while maintaining a fixed inference-time memory footprint, avoiding external episode banks, and requiring no task-specific memory labels. On RMBench, PSM raises the total average success rate of Diffusion Policy from 5.8% to 26.6% and that of Mem-0 from 39.2% to 48.2%. Mem-0+PSM achieves the highest total average among the evaluated methods and the best result on six of nine tasks. In real-world evaluation, PSM improves the average success rate from 19.2% to 27.5%. These results demonstrate the potential of learned policy-sufficient memory to support effective decision-making in memory-dependent manipulation. The project repository is at https://github.com/VDIGPKU/PSM.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05151v1
- Authors: Junyang Shu, Yongtao Wang
- Published: 2026-12-03T07:27:49Z
- Age days: 2

</details>
