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
url: "https://arxiv.org/abs/2612.16581v1"
published: "2026-12-10T11:39:09Z"
age_days: 2
score: 29
created: 2026-12-13
concepts: ["世界模型"]
---

# CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> CDO 只用分开的单任务轨迹训练，就让同一个生成器在执行时交织探索、导航和动态避障。它根据场景连续调整送入生成器的条件，使绕障时也能保留原来的导航目标。

## 问题

手头的离线轨迹通常各自只演示一种行为，缺少什么时候切换、怎么边绕障边赶向目标的示教。先识别任务再切换策略，要求每一刻都能定下一个任务类别。但障碍突然进入路线时，机器人经常需要同时改走位和保留目的地，明确的切换点很难定义 [S5](https://arxiv.org/html/2612.16581v1#Sx1.p1.1)[S7](https://arxiv.org/html/2612.16581v1#Sx1.p2.1) [S8](https://arxiv.org/html/2612.16581v1#Sx1.p3.1)[S14](https://arxiv.org/html/2612.16581v1#Sx3.p1.1)。

### 用一个例子理解

理解用例（非论文实验）。机器人正往走廊尽头的目标点走，局部占据图显示一辆推车从侧门进入。CDO 用当前地图和目标修改轨迹条件，解码器输出一段先侧绕、再朝目标前进的路点，由底层控制器跟踪。

## 创新点或方法

CDO 把改动放在扩散轨迹解码器的输入。训练片段提供机器人状态、局部占据图与目标位置等条件。算子根据上下文沿学到的方向调整条件表示，再控制这些调整是集中还是混合。算子与共享解码器用无任务标签的专家片段联合训练，解码器学会给带噪轨迹去噪。部署时，当前状态、持续更新的占据记忆和可观测目标驱动同一解码器生成轨迹，由下游控制器跟踪 [S15](https://arxiv.org/html/2612.16581v1#Sx3.p3.1) [S16](https://arxiv.org/html/2612.16581v1#Sx4.p1.1) [S17](https://arxiv.org/html/2612.16581v1#Sx4.p2.1) [S18](https://arxiv.org/html/2612.16581v1#Sx4.E1) [S19](https://arxiv.org/html/2612.16581v1#Sx4.p3.1) [S20](https://arxiv.org/html/2612.16581v1#Sx4.p4.1) [S21](https://arxiv.org/html/2612.16581v1#Sx4.p5.1) [S22](https://arxiv.org/html/2612.16581v1#Sx4.E2) [S23](https://arxiv.org/html/2612.16581v1#Sx4.p5.2) [S24](https://arxiv.org/html/2612.16581v1#Sx4.p6.1) [S25](https://arxiv.org/html/2612.16581v1#Sx4.p7.1)[S38](https://arxiv.org/html/2612.16581v1#Sx6.p1.1)。

### 方法如何工作

1. 用状态、局部地图与目标描述每段专家轨迹，让探索、导航和避障片段共享同一种输入输出格式。
2. 把条件压成上下文，让算子决定沿哪些学到的方向调整条件，以及多种调整混合多少。
3. 用调整后的条件训练共享解码器去噪，使它从同一种表示生成连贯的轨迹。
4. 部署时根据新观测重算条件，从噪声生成当前轨迹，由下游控制器跟踪路点。

### 必要术语

- 条件变形：按场景改写输入模型的特征表示；本文用它改变共享生成器倾向输出的轨迹。
- 歧义门控：根据上下文调节多种调整混合的程度；本文用它在行为明确时集中调整，在过渡处保留多种需求。
- 扩散轨迹解码器：把一串带噪的轨迹状态逐步变成有结构的轨迹；本文让各种行为共用这一生成器。

## 证据

标准仿真中，机器人在连续探索并前往刷新的目标时要避让静态和动态障碍。对比离线、扩散、在线和分层 RL 基线，CDO 五种子平均成功率为 94.9%，无碰撞到达目标数为 3.96，EDMP 为 3.61。CDO 的静态和动态碰撞率分别为 3.4% 和 2.0% [S27](https://arxiv.org/html/2612.16581v1#Sx5.T1.1) [S28](https://arxiv.org/html/2612.16581v1#Sx5.T1) [S29](https://arxiv.org/html/2612.16581v1#Sx5.T2.1) [S30](https://arxiv.org/html/2612.16581v1#Sx5.T2) [S31](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p1.1) [S32](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p2.1) [S33](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p3.1) [S34](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p1.1)。最难的分布外条件下，完整模型成功率为 55.0%，去掉算子后为 40.4%，支持算子在该实验中的贡献 [S29](https://arxiv.org/html/2612.16581v1#Sx5.T2.1) [S30](https://arxiv.org/html/2612.16581v1#Sx5.T2)。真机无需测试时调参，动捕场四类场景共 40 次成功 38 次，车库另展示了依靠机载估计连续到达目标，节选未给车库汇总成功率 [S32](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p2.1)[S35](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p4.1) [S36](https://arxiv.org/html/2612.16581v1#Sx5.F4) [S37](https://arxiv.org/html/2612.16581v1#Sx5.T3.1)。

## 局限

作者指出验证只覆盖所测三种行为，变形基的数量预先设定，部署依赖下游跟踪器且缺少形式化安全保证 [S38](https://arxiv.org/html/2612.16581v1#Sx6.p1.1)。我的核查重点是门控究竟用了哪些观测线索，以及当占据图有遮挡或延迟时，生成的绕行是否仍能被实际控制器跟上。

- **判断**：值得读到分布外消融和真机设置，可据此判断输入调制在什么难度范围内有用，以及实机结果依赖怎样的状态估计。

## 研究关联

当不同技能可以共享同一种轨迹输出、冲突又集中在局部决策时，可以从条件表示入手学组合。评估时同时看无碰撞到达的目标数与碰撞率，能区分真正边走边躲和主要靠少走来降低碰撞。

### 下一步读哪里

从 [S23](https://arxiv.org/html/2612.16581v1#Sx4.p5.2) [S24](https://arxiv.org/html/2612.16581v1#Sx4.p6.1) [S25](https://arxiv.org/html/2612.16581v1#Sx4.p7.1) 找完整门控公式，核查混合权重由什么信号决定。对照 [S29](https://arxiv.org/html/2612.16581v1#Sx5.T2.1) [S30](https://arxiv.org/html/2612.16581v1#Sx5.T2) 的完整、均匀权重与去算子版本，再结合 [S32](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p2.1)[S35](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p4.1) [S36](https://arxiv.org/html/2612.16581v1#Sx5.F4) [S37](https://arxiv.org/html/2612.16581v1#Sx5.T3.1) 检查动捕和机载估计各自提供了哪些输入。

- **概念**：世界模型
- **筛选分数**：29
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.16581v1
- 获取时间：2026-12-13T00:13:29.580221+00:00
- [S1] [CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation · 正文段落 1](https://arxiv.org/html/2612.16581v1#abstract1.1)
- [S2] [CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation · 正文段落 2](https://arxiv.org/html/2612.16581v1#p1.1)
- [S3] [CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation · 正文段落 3](https://arxiv.org/html/2612.16581v1#p1.2)
- [S4] [CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation · 正文段落 4](https://arxiv.org/html/2612.16581v1#p1.3)
- [S5] [Introduction · 正文段落 9](https://arxiv.org/html/2612.16581v1#Sx1.p1.1)
- [S6] [Introduction · 正文段落 10](https://arxiv.org/html/2612.16581v1#Sx1.F1)
- [S7] [Introduction · 正文段落 11](https://arxiv.org/html/2612.16581v1#Sx1.p2.1)
- [S8] [Introduction · 正文段落 12](https://arxiv.org/html/2612.16581v1#Sx1.p3.1)
- [S9] [Introduction · 正文段落 14](https://arxiv.org/html/2612.16581v1#Sx1.p4.1)
- [S10] [Introduction · 正文段落 16](https://arxiv.org/html/2612.16581v1#Sx1.I1.i1)
- [S11] [Introduction · 正文段落 17](https://arxiv.org/html/2612.16581v1#Sx1.I1.i2)
- [S12] [Introduction · 正文段落 18](https://arxiv.org/html/2612.16581v1#Sx1.I1.i3)
- [S13] [Related Work · 正文段落 19](https://arxiv.org/html/2612.16581v1#Sx2.p1.1)
- [S14] [Problem Formulation · 正文段落 21](https://arxiv.org/html/2612.16581v1#Sx3.p1.1)
- [S15] [Problem Formulation · 正文段落 23](https://arxiv.org/html/2612.16581v1#Sx3.p3.1)
- [S16] [Method · 正文段落 24](https://arxiv.org/html/2612.16581v1#Sx4.p1.1)
- [S17] [Method · 正文段落 25](https://arxiv.org/html/2612.16581v1#Sx4.p2.1)
- [S18] [Method · 正文段落 26](https://arxiv.org/html/2612.16581v1#Sx4.E1)
- [S19] [Method · 正文段落 27](https://arxiv.org/html/2612.16581v1#Sx4.p3.1)
- [S20] [Method · 正文段落 28](https://arxiv.org/html/2612.16581v1#Sx4.p4.1)
- [S21] [Method · 正文段落 29](https://arxiv.org/html/2612.16581v1#Sx4.p5.1)
- [S22] [Method · 正文段落 30](https://arxiv.org/html/2612.16581v1#Sx4.E2)
- [S23] [Method · 正文段落 31](https://arxiv.org/html/2612.16581v1#Sx4.p5.2)
- [S24] [Method · 正文段落 32](https://arxiv.org/html/2612.16581v1#Sx4.p6.1)
- [S25] [Method · 正文段落 33](https://arxiv.org/html/2612.16581v1#Sx4.p7.1)
- [S26] [Experiments · 正文段落 59](https://arxiv.org/html/2612.16581v1#Sx5.p1.1)
- [S27] [Experimental Setup · 正文段落 60](https://arxiv.org/html/2612.16581v1#Sx5.T1.1)
- [S28] [Experimental Setup · 正文段落 61](https://arxiv.org/html/2612.16581v1#Sx5.T1)
- [S29] [Experimental Setup · 正文段落 62](https://arxiv.org/html/2612.16581v1#Sx5.T2.1)
- [S30] [Experimental Setup · 正文段落 63](https://arxiv.org/html/2612.16581v1#Sx5.T2)
- [S31] [Experimental Setup · 正文段落 64](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p1.1)
- [S32] [Experimental Setup · 正文段落 65](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p2.1)
- [S33] [Experimental Setup · 正文段落 66](https://arxiv.org/html/2612.16581v1#Sx5.SSx1.p3.1)
- [S34] [Main Results · 正文段落 67](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p1.1)
- [S35] [Main Results · 正文段落 73](https://arxiv.org/html/2612.16581v1#Sx5.SSx2.p4.1)
- [S36] [Main Results · 正文段落 74](https://arxiv.org/html/2612.16581v1#Sx5.F4)
- [S37] [Main Results · 正文段落 75](https://arxiv.org/html/2612.16581v1#Sx5.T3.1)
- [S38] [Conclusion · 正文段落 80](https://arxiv.org/html/2612.16581v1#Sx6.p1.1)
- [S39] [Technical Appendix · 正文段落 81](https://arxiv.org/html/2612.16581v1#Ax1.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/CDO Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Genera.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Multi-task trajectory generation is a fundamental challenge in robotics, as real-world robots must execute complex sequences of behaviors such as exploration, navigation, and dynamic obstacle avoidance. Yet the offline data available for this are mostly disjoint single-task fragments that lack any multi-task switching annotations, and exhaustively collecting datasets that cover the random combinations of tasks is impractical. Existing approaches infer the task and then switch among specialized policies or feed an inferred task token to a multi-task policy, thus depending on task labels and treating tasks as mutually exclusive. We instead make the network itself learn to adapt across tasks, without task-label supervision and without producing a task token to feed a downstream generator. We cast multi-task trajectory generation as conditioning deformation, continuously reshaping the geometry of the conditioning signal through a learned operator, so that adaptive behavior emerges from a single shared trajectory decoder without task labels, task tokens, or an external switching controller. A selective, ambiguity-gated modulation further lets the policy commit to a single behavior when the context is unambiguous and blend behaviors in transitional regions, yielding cross-task continuity such as goal-preserving dynamic avoidance. Across extensive simulation and real-robot experiments, our method outperforms various strong baselines while achieving transfer to physical robots without test-time tuning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16581v1
- Authors: Yubo Dong, Ziqin Xiong, Jianan Li, Penghui Yang, Liansheng Wang, Bin Zhao, Peng Dong, Zhigang Wang
- Published: 2026-12-10T11:39:09Z
- Age days: 2

</details>
