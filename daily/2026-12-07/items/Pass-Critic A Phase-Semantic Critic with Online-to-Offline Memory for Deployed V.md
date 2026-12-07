---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: body-excerpts
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.05317v1"
published: "2026-12-03T09:19:27Z"
age_days: 3
score: 32
created: 2026-12-07
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> Pass-Critic 给 VLA 的候选动作判断时机和可行性，区分能推进、做早了、已经做过和做不了，再决定是否替换默认动作。Dual Memory 把执行后的反馈留给同一任务的后续轮次，用来改进判断和候选生成。

## 问题

长任务里，一段动作本身合理也可能在当前阶段出错。门没打开就试图放入物品，物品已经放好又放一次，或路径被挡住，这三种情况可能得到相近的低分，却需要推迟、跳过或重采样。单次解码容易直接执行这些动作，单一评分也很难告诉控制器下一步该怎么处理 [S4](https://arxiv.org/html/2612.05317v1#Sx1.p1.1) [S5](https://arxiv.org/html/2612.05317v1#Sx1.p2.1)。

### 用一个例子理解

理解用例（非论文实验）。机器人要先拉开抽屉，再把茶盒放进去。当前图像显示抽屉还关着，放茶盒的备选被判为过早，拉抽屉的备选被判为可推进。后者通过接受检验才替换默认动作，执行后用新图像检查抽屉是否打开，把判断和反馈留给后续检索。

## 创新点或方法

任务开始前，用语言模型生成带先决关系的阶段图，并与参考图核验。另行训练的进度估计器根据当前画面判断哪些阶段已完成，由此找出此刻可推进的阶段。候选判别器在部署前训练，部署时它和 VLA 的权重都固定。每轮保留默认动作并生成备选，只有能推进任务且通过校准接受检验的备选才可替换默认动作。其他判定可触发有限次恢复。在线记忆记录近期判断和执行反馈，离线记忆汇总经过验证的记录，供后续同任务轮次按阶段检索 [S11](https://arxiv.org/html/2612.05317v1#Sx3.SSx1.p1.1) [S12](https://arxiv.org/html/2612.05317v1#Sx3.SSx1.p2.1) [S13](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px1.p1.1) [S14](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px3.p1.2) [S15](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px4.p1.2)[S17](https://arxiv.org/html/2612.05317v1#Sx3.SSx3.SSS0.Px3.p2.1)[S21](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px3.p1.1)[S35](https://arxiv.org/html/2612.05317v1#A4.SS4.p1.1)。

### 方法如何工作

1. 从 RGB 估计已完成阶段，再沿阶段图筛出先决条件已满足的未完成阶段，确定本轮该推进什么。
2. 保留默认解码并采样备选，逐条判断阶段关系和可行性，再用排序和校准门槛决定哪些备选能替换默认动作。
3. 执行所选动作并记录进度反馈，经汇总后按阶段检索同任务经验，帮助后续轮次评估和生成候选。

### 必要术语

- 进度前沿：先决条件已满足、眼下可以做的未完成阶段集合；它给候选动作提供时机参照。
- 锚点：原策略本来会执行的默认解码；它为判断备选是否值得替换提供参照。
- 校准接受检验：用留出数据定替换门槛；它约束替换默认动作带来的特定风险。

## 证据

定量结果来自四个仿真基准。仅用 Pass-Critic，相比 π₀.₅ 单次解码，RoboTwin 2.0 成功率从 43.5% 到 58.5%，LIBERO-10 从 93.0% 到 97.5%，CALVIN 平均完成链长从 3.65 到 4.08，ManiSkill3 的监督微调和强化学习微调策略分别从 55.0% 到 62.0%、从 80.0% 到 86.0% [S16](https://arxiv.org/html/2612.05317v1#Sx3.T1.1)[S20](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px2.p1.1)[S33](https://arxiv.org/html/2612.05317v1#Sx4.SSx4.SSS0.Px4.p1.1)。RoboTwin 同候选的消融中，标量输出为 49.5%，四类判定为 56.5% [S23](https://arxiv.org/html/2612.05317v1#Sx4.T2.1) [S24](https://arxiv.org/html/2612.05317v1#Sx4.T2) [S25](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p2.1)。另一个顺序部署协议里，双记忆把匹配的无记忆控制器从 59.0% 提到 61.1% [S21](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px3.p1.1)[S31](https://arxiv.org/html/2612.05317v1#Sx4.T4)。

## 局限

作者指出阶段估计会出错，候选全都不合适时也无法靠选择补救。真机证据是定性的，记忆只验证了同任务复用 [S33](https://arxiv.org/html/2612.05317v1#Sx4.SSx4.SSS0.Px4.p1.1)。按判定类型恢复比盲目重采样高 1.5 个百分点，但差异未达显著 [S26](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p3.1)。我会核查阶段被持续误判时，自评反馈会怎样影响离线记忆。

- **判断**：值得读到语义输出消融和顺序部署对照，因为前者检验四类判断的贡献，后者才单独回答跨轮复用值多少。

## 研究关联

判断器的输出可以直接服务于控制决策。只要阶段完成与否能从观测判断，就可以先用阶段关系筛掉时机不对的动作，再对可执行的动作排序。四类判断的消融比单纯对比贪心解码更能说明这一步的作用。

### 下一步读哪里

先对照 [S13](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px1.p1.1)[S19](https://arxiv.org/html/2612.05317v1#Sx4.SSx1.SSS0.Px2.p1.1) 检查参考图和进度估计如何决定可推进阶段。再读 [S34](https://arxiv.org/html/2612.05317v1#A2.SS4.SSS0.Px3.p1.2)，确认风险校准约束的是哪一个联合事件。最后看 [S21](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px3.p1.1)[S31](https://arxiv.org/html/2612.05317v1#Sx4.T4) [S32](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.SSS0.Px1.p1.1) 如何在匹配预算下检验记忆，尤其是打乱阶段和结果关联后的变化。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.05317v1
- 获取时间：2026-12-07T00:10:15.180576+00:00
- [S1] [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies · 正文段落 1](https://arxiv.org/html/2612.05317v1#abstract1.1)
- [S2] [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies · 正文段落 2](https://arxiv.org/html/2612.05317v1#p1.1)
- [S3] [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies · 正文段落 3](https://arxiv.org/html/2612.05317v1#p1.2)
- [S4] [Introduction · 正文段落 4](https://arxiv.org/html/2612.05317v1#Sx1.p1.1)
- [S5] [Introduction · 正文段落 6](https://arxiv.org/html/2612.05317v1#Sx1.p2.1)
- [S6] [Introduction · 正文段落 8](https://arxiv.org/html/2612.05317v1#Sx1.p4.1)
- [S7] [Introduction · 正文段落 9](https://arxiv.org/html/2612.05317v1#Sx1.I1.i1)
- [S8] [Introduction · 正文段落 11](https://arxiv.org/html/2612.05317v1#Sx1.I1.i3)
- [S9] [Related Work · 正文段落 12](https://arxiv.org/html/2612.05317v1#Sx2.p1.1)
- [S10] [Related Work · 正文段落 13](https://arxiv.org/html/2612.05317v1#Sx2.p2.1)
- [S11] [Problem Statement · 正文段落 15](https://arxiv.org/html/2612.05317v1#Sx3.SSx1.p1.1)
- [S12] [Problem Statement · 正文段落 16](https://arxiv.org/html/2612.05317v1#Sx3.SSx1.p2.1)
- [S13] [Progress frontier. · 正文段落 17](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px1.p1.1)
- [S14] [Candidate representation. · 正文段落 26](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px3.p1.2)
- [S15] [Decision rule. · 正文段落 29](https://arxiv.org/html/2612.05317v1#Sx3.SSx2.SSS0.Px4.p1.2)
- [S16] [Decision rule. · 正文段落 30](https://arxiv.org/html/2612.05317v1#Sx3.T1.1)
- [S17] [Phase-aligned retrieval. · 正文段落 38](https://arxiv.org/html/2612.05317v1#Sx3.SSx3.SSS0.Px3.p2.1)
- [S18] [Experiments · 正文段落 39](https://arxiv.org/html/2612.05317v1#Sx4.p1.1)
- [S19] [Base policy and candidates. · 正文段落 42](https://arxiv.org/html/2612.05317v1#Sx4.SSx1.SSS0.Px2.p1.1)
- [S20] [Results across benchmarks and base policies. · 正文段落 48](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px2.p1.1)
- [S21] [Memory pathways and controls. · 正文段落 49](https://arxiv.org/html/2612.05317v1#Sx4.SSx2.SSS0.Px3.p1.1)
- [S22] [Ablation Study · 正文段落 51](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p1.1)
- [S23] [Ablation Study · 正文段落 52](https://arxiv.org/html/2612.05317v1#Sx4.T2.1)
- [S24] [Ablation Study · 正文段落 53](https://arxiv.org/html/2612.05317v1#Sx4.T2)
- [S25] [Ablation Study · 正文段落 54](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p2.1)
- [S26] [Ablation Study · 正文段落 55](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p3.1)
- [S27] [Ablation Study · 正文段落 56](https://arxiv.org/html/2612.05317v1#Sx4.T3.1)
- [S28] [Ablation Study · 正文段落 57](https://arxiv.org/html/2612.05317v1#Sx4.T3)
- [S29] [Ablation Study · 正文段落 58](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.p4.1)
- [S30] [Ablation Study · 正文段落 59](https://arxiv.org/html/2612.05317v1#Sx4.F5)
- [S31] [Memory pathways and controls. · 正文段落 61](https://arxiv.org/html/2612.05317v1#Sx4.T4)
- [S32] [Memory pathways and controls. · 正文段落 62](https://arxiv.org/html/2612.05317v1#Sx4.SSx3.SSS0.Px1.p1.1)
- [S33] [Limitations. · 正文段落 66](https://arxiv.org/html/2612.05317v1#Sx4.SSx4.SSS0.Px4.p1.1)
- [S34] [Proposition 1 (Finite-sample override-risk control for calibrated acceptance (split conformal)). · 正文段落 101](https://arxiv.org/html/2612.05317v1#A2.SS4.SSS0.Px3.p1.2)
- [S35] [D.4 Architecture and Supervision · 正文段落 165](https://arxiv.org/html/2612.05317v1#A4.SS4.p1.1)
- [S36] [Two execution paths and the constant-anchor control. · 正文段落 211](https://arxiv.org/html/2612.05317v1#A6.SS1.SSS0.Px1.p1.1)
- [S37] [Method arms. · 正文段落 214](https://arxiv.org/html/2612.05317v1#A6.SS3.SSS0.Px1.p1.1)
- [S38] [L.6 Dual Memory over Time · 正文段落 307](https://arxiv.org/html/2612.05317v1#A12.SS6.p1.1)
- [S39] [Appendix P Extended Method Comparison · 正文段落 343](https://arxiv.org/html/2612.05317v1#A16.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/Pass-Critic A Phase-Semantic Critic with Online-to-Offline Memory for Deployed V.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-loop control framework that integrates semantic verification with experience reuse for more reliable and adaptive policy execution. Specifically, we propose a Phase-semantic Critic (Pass-Critic), which grounds each candidate chunk in the inferred task progress and classifies it into one of four states: Progressing, Premature, Redundant, or Infeasible. Only candidates verified as Progressing and passing a calibrated acceptance test are allowed to replace the default action chunk, while the other verdicts trigger their respective recovery procedures with bounded retries. We further propose an online-to-offline dual-memory mechanism, in which online memory records recent decisions and feedback during execution, while offline memory consolidates validated experiences across episodes for phase-aware candidate evaluation and generation. Extensive experiments across four manipulation benchmarks demonstrate the effectiveness of our framework. In particular, Pass-Critic improves the success rate of the $π_{0.5}$ policy by up to 15.0 percentage points, while Dual Memory further increases the success rate of a strong controller from 59.0% to 61.1%. The code is available at https://github.com/dreamkeeperhu/Pass-Critic.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05317v1
- Authors: Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du, Shuai Shen, Yang Li
- Published: 2026-12-03T09:19:27Z
- Age days: 3

</details>
