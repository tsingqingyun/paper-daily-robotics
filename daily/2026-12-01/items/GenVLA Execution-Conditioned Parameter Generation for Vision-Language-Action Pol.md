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
url: "https://arxiv.org/abs/2611.39395v1"
published: "2026-11-29T06:30:29Z"
age_days: 1
score: 36
created: 2026-12-01
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies

> [!summary] 这篇论文到底做了什么（基于摘要）
> GenVLA 让 VLA 在同一次操作中随执行进度改变参数。它用当前视觉语言特征和短期执行历史，给骨干和动作模块即时生成低秩更新。

## 问题

一条指令里往往包含多种控制要求。靠近物体要调整位置，抓住后要维持接触，放下时又得控制释放。常规 LoRA 在训练结束后对这些阶段使用同一组权重改动。摘要指出，已有随时间变化的适配方式也会受预设条件结构限制。这里要解决的是，同一任务内部怎样随着实际执行情况改变控制。

### 用一个例子理解

理解用例（非论文实验）：输入“把杯子放上托盘”、当前画面和近期动作。接近杯子时，生成器依据画面与历史给出一组更新，策略输出对准动作。杯子被抓住后，新画面和历史触发另一组更新，策略再输出搬运与放置动作。

## 创新点或方法

GenVLA 把固定低秩改动换成一个按执行状态生成改动的机制。生成器读当前视觉语言特征和短期执行历史，为视觉语言骨干和动作专家产生更新。每次更新仍是低秩的，但一次操作中可以用到多组不同的更新。训练无需显式阶段标签，具体损失、历史窗口和更新频率未说明。推理时用当前输入生成更新并执行动作，环境变化再进入下一轮输入。这个闭环无需在线优化。

### 方法如何工作

1. 把当前视觉语言特征和近期执行信息送给生成器，为它提供任务要求、现状及刚发生的动作线索。
2. 生成骨干与动作专家的低秩更新，让感知表示和动作计算都可随执行状态改变。
3. 使用当前更新输出动作，使同一指令能产生与当前进度相配的控制行为。
4. 动作改变环境后，用新观测和更新后的历史再次生成参数，使适配跟随实际操作推进。

### 必要术语

- 低秩更新：用低秩矩阵表示权重改动；本文用它限制单次更新的规模。
- 条件参数生成：依据当前输入计算要使用的权重改动；本文让生成结果随观测和执行历史变化。
- 闭环执行：执行动作后重新观测并据此决定后续动作；本文也在这个循环中更新适配参数。

## 证据

摘要报告在 LIBERO、RoboTwin 2.0 和真实操作中测试。LIBERO 使用秩为 4 的更新，平均成功率为 93.0%。作者还报告消融支持动态生成的收益，参数空间分析发现更新随操作进程出现有结构的变化。摘要没有列出静态或时间自适应对照的具体成绩、RoboTwin 2.0 与真机的成功率，也没有给运行开销。93.0% 直接描述的是 LIBERO 上的结果。

## 局限

作者报告的阶段与参数变化是相关性。要判断这类变化是否在因果上帮助了控制，我会看固定、错位或替换生成更新时成绩怎样，并核查比较是否对齐参数量与训练预算。摘要提到真机测试，但没给出足够细节判断仿真中的收益是否在真机上同样出现。

- **判断**：值得读到动态与静态适配的匹配消融，阶段对应的参数分析适合放在其后看。

## 研究关联

如果操作失败集中在行为切换处，可以把短期历史用在适配器上，允许控制模型随进度改变。这个设计尤其适合检查两段视觉相近、下一步却不同的操作，例如夹爪位于同一位置时刚要闭合，或已夹持并准备抬起。

### 下一步读哪里

核查历史里存了哪些量、生成在哪个频率运行，以及骨干和动作专家的低秩更新应用到哪些位置。再找静态 LoRA、历史移除和固定生成更新的对照，并看真机控制周期能否容纳额外计算。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/GenVLA Execution-Conditioned Parameter Generation for Vision-Language-Action Pol.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Pretrained Vision-Language-Action (VLA) models provide a powerful foundation for robot manipulation, yet adapting them to heterogeneous control demands remains challenging. Such heterogeneity arises not only across tasks but also within individual executions, where manipulation transitions through approach, grasping, transport, and placement, each requiring distinct control behaviors. Conventional low-rank adaptation (LoRA) relies on static parameter updates, while temporally adaptive variants remain constrained by predefined conditioning structures. We introduce GenVLA, an execution-conditioned parameter generation framework that dynamically synthesizes low-rank updates for a VLA's vision-language backbone and action expert from current visual-language features and short-term execution history. By generating distinct updates throughout closed-loop execution, GenVLA constructs an expressive parameter family from individually low-rank adaptations. Importantly, these generated updates exhibit structured variations associated with evolving manipulation stages, without requiring explicit phase supervision or online optimization. Experiments on LIBERO, RoboTwin 2.0, and real-world manipulation demonstrate strong performance, achieving 93.0% average success rate on LIBERO with rank-4 updates. Further ablations and parameter-space analyses validate the benefits of dynamic generation and reveal execution-dependent adaptation patterns. Code will be available soon.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39395v1
- Authors: Zhaofeng Hu, Leyao Wang, Minghui Wu, Tianyu Fu, Chenxu Zhao, Qinbo Zhang, Haoyu Chen, Kai Wang, Sifan Zhou, Xiaobo Wang, Ci-Jyun Liang, Shuo Wang
- Published: 2026-11-29T06:30:29Z
- Age days: 1

</details>
