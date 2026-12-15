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
url: "https://arxiv.org/abs/2612.18079v1"
published: "2026-12-11T07:18:56Z"
age_days: 3
score: 40
created: 2026-12-15
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# A Generalist via Latent Actions for Real-World Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> GLA 用大量没有机器人控制标签的视频学习操作，再用有动作记录的机器人数据学习如何真正执行。关键是 MVP-LAM v2 能把不同视角拍到的同一次操作归纳成一个共享的动作编码。

## 问题

人类操作视频很丰富，却没有机械臂的关节指令。通过手部追踪再把动作映射到机器人，需要针对不同身体结构处理。以前的 MVP-LAM 又要求固定数量的相机，同一个动作在不同视角下会产生多份编码，难以把单视角人类视频和多视角机器人录像放在一起训练。[S4](https://arxiv.org/html/2612.18079v1#S1.p2.1)[S9](https://arxiv.org/html/2612.18079v1#S2.SS2.SSS0.Px1.p1.1)[S41](https://arxiv.org/html/2612.18079v1#A3.SS1.SSS0.Px1.p1.1)

### 用一个例子理解

理解用例（非论文实验）：输入人从侧面拉开抽屉的视频，以及机器人从正面和顶部拍摄的开抽屉录像。教师提取与拉开动作相关的编码，GLA 学习根据画面和指令预测它，同时用机器人记录学习夹爪位移。部署时看到新抽屉，输出接近把手并向外拉的连续动作。

## 创新点或方法

MVP-LAM v2 先学习与任务无关的视觉变化，再汇总不同相机看到的变化，提取共享的离散潜动作。训练完成后冻结它，作为生成监督标签的老师。GLA 在约1.41万小时的人类和机器人视频上预训练，视觉语言模型学习预测潜动作，动作专家则只从有控制标签的机器人数据学习连续动作。推理时，动作专家根据视觉语言特征逐步生成可执行的动作序列，每段覆盖16步。潜动作主要提供训练监督，节选没有要求部署时先解码潜动作才能控制机器人。[S7](https://arxiv.org/html/2612.18079v1#S1.F2)[S14](https://arxiv.org/html/2612.18079v1#S3.SS2.p1.5)[S16](https://arxiv.org/html/2612.18079v1#S4.SS2.p1.1) [S17](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p1.1) [S18](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p2.1) [S19](https://arxiv.org/html/2612.18079v1#S4.Ex7) [S20](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p2.2) [S21](https://arxiv.org/html/2612.18079v1#S4.Ex8) [S22](https://arxiv.org/html/2612.18079v1#S4.Ex9)[S37](https://arxiv.org/html/2612.18079v1#S7.SS1.p1.1)

### 方法如何工作

1. 把同步视频转成视觉特征，先学习与任务无关的变化，为分离真正的操作信息做准备。
2. 汇总可用视角的画面变化，得到同一次操作共享的离散编码，使不同相机数量的数据可以共同训练。
3. 冻结潜动作教师，给人类和机器人视频生成统一标签，让视觉语言模型学习预测操作变化。
4. 对有真实控制记录的样本，同时训练动作专家生成连续动作，只计算对应机器人有效控制维度的误差。
5. 部署时利用当前视觉语言特征生成动作段，把预训练获得的操作知识用于实际控制。

### 必要术语

- 潜动作：从前后画面的变化中自动学出的动作编码；让缺少关节指令的视频也能提供监督。
- 视角一致性：同一次操作从不同相机观察时共享动作含义；减少相机差异对动作学习的干扰。
- 流匹配：学习如何把随机噪声逐步变成目标数据；本文用它生成连续机器人动作。
- 任务进度：按已完成的任务阶段计分；用于衡量真机部分完成的程度，不能直接等同于整项成功率。

## 证据

对比包括 UniVLA、π₀系列、GR00T-N1系列和 MolmoAct2。[S23](https://arxiv.org/html/2612.18079v1#S5.SS1.p1.1) 在预训练未覆盖的 OMY 单臂和 AI Worker 双臂真机上，任务微调后的平均进度为80%，新视角下为80%，新环境下为59%。经过多任务后训练，在四个保留任务上无需专项微调，平均进度为80%。这些指标允许部分完成。[S29](https://arxiv.org/html/2612.18079v1#S5.SS3.p1.1) [S30](https://arxiv.org/html/2612.18079v1#S5.F6) [S31](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p1.1) [S32](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p2.1) 仿真消融还发现，仅用机器人动作预训练会降低零样本表现，加入潜动作监督后得到恢复。[S35](https://arxiv.org/html/2612.18079v1#S5.SS4.p2.1)

## 局限

作者承认效果高度依赖潜动作质量，训练未覆盖的语言仍然困难。[S38](https://arxiv.org/html/2612.18079v1#S7.SS2.p1.1) 人类视频还带来了更丰富的语言描述，因此现有消融和词向量分布不足以单独证明收益全部来自观察人类动作。[S35](https://arxiv.org/html/2612.18079v1#S5.SS4.p2.1) [S36](https://arxiv.org/html/2612.18079v1#S5.SS4.p3.1)

- **判断**：值得精读潜动作教师和预训练消融，尤其要弄清为什么增加机器人动作数据反而可能损害零样本能力。

## 研究关联

扩充视频数据前，值得先检查学到的编码是否保留了实际动作信息。例如，同一次拉抽屉从不同角度看，编码是否一致，同时能否区分拉开和推回。这样的检查能帮助判断新增视频究竟提供了动作知识，还是主要增加了视觉变化。

### 下一步读哪里

从 [S41](https://arxiv.org/html/2612.18079v1#A3.SS1.SSS0.Px1.p1.1) 看旧方法为什么难以混用不同相机配置，再读 [S16](https://arxiv.org/html/2612.18079v1#S4.SS2.p1.1) [S17](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p1.1) [S18](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p2.1) [S19](https://arxiv.org/html/2612.18079v1#S4.Ex7) [S20](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p2.2) [S21](https://arxiv.org/html/2612.18079v1#S4.Ex8) [S22](https://arxiv.org/html/2612.18079v1#S4.Ex9) 区分潜动作预测和连续控制。重点核查 [S34](https://arxiv.org/html/2612.18079v1#S5.SS4.p1.1) [S35](https://arxiv.org/html/2612.18079v1#S5.SS4.p2.1) [S36](https://arxiv.org/html/2612.18079v1#S5.SS4.p3.1) 各阶段的数据规模和训练预算，以及 [S29](https://arxiv.org/html/2612.18079v1#S5.SS3.p1.1) [S30](https://arxiv.org/html/2612.18079v1#S5.F6) [S31](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p1.1) [S32](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p2.1) 中任务进度如何换算、完整成功率有多高。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：40
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.18079v1
- 获取时间：2026-12-15T00:13:39.886213+00:00
- [S1] [A Generalist via Latent Actions for Real-World Robot Manipulation · 正文段落 1](https://arxiv.org/html/2612.18079v1#abstract1.1)
- [S2] [A Generalist via Latent Actions for Real-World Robot Manipulation · 正文段落 2](https://arxiv.org/html/2612.18079v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.18079v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.18079v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.18079v1#S1.p4.1)
- [S6] [1 Introduction · 正文段落 7](https://arxiv.org/html/2612.18079v1#S1.p5.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.18079v1#S1.F2)
- [S8] [2.1 Generalist robot manipulation policies · 正文段落 9](https://arxiv.org/html/2612.18079v1#S2.SS1.p1.1)
- [S9] [2.2 Learning to act from videos · 正文段落 10](https://arxiv.org/html/2612.18079v1#S2.SS2.SSS0.Px1.p1.1)
- [S10] [2.2 Learning to act from videos · 正文段落 11](https://arxiv.org/html/2612.18079v1#S2.SS2.SSS0.Px2.p1.1)
- [S11] [2.2 Learning to act from videos · 正文段落 12](https://arxiv.org/html/2612.18079v1#S2.SS2.SSS0.Px2.p2.1)
- [S12] [3 MVP-LAM v2 · 正文段落 13](https://arxiv.org/html/2612.18079v1#S3.p1.1)
- [S13] [3.1 Stage 1: Learning task-irrelevant latent actions · 正文段落 18](https://arxiv.org/html/2612.18079v1#S3.SS1.p1.2)
- [S14] [3.2 Stage 2: Learning view-consistent latent actions · 正文段落 29](https://arxiv.org/html/2612.18079v1#S3.SS2.p1.5)
- [S15] [3.2 Stage 2: Learning view-consistent latent actions · 正文段落 30](https://arxiv.org/html/2612.18079v1#S3.T1)
- [S16] [4.2 Training objectives · 正文段落 33](https://arxiv.org/html/2612.18079v1#S4.SS2.p1.1)
- [S17] [4.2 Training objectives · 正文段落 34](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p1.1)
- [S18] [4.2 Training objectives · 正文段落 35](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p2.1)
- [S19] [4.2 Training objectives · 正文段落 36](https://arxiv.org/html/2612.18079v1#S4.Ex7)
- [S20] [4.2 Training objectives · 正文段落 37](https://arxiv.org/html/2612.18079v1#S4.SS2.SSS0.Px1.p2.2)
- [S21] [4.2 Training objectives · 正文段落 38](https://arxiv.org/html/2612.18079v1#S4.Ex8)
- [S22] [4.2 Training objectives · 正文段落 40](https://arxiv.org/html/2612.18079v1#S4.Ex9)
- [S23] [5.1 Baselines · 正文段落 52](https://arxiv.org/html/2612.18079v1#S5.SS1.p1.1)
- [S24] [5.1 Baselines · 正文段落 53](https://arxiv.org/html/2612.18079v1#S5.F4)
- [S25] [5.2 Simulation benchmarks · 正文段落 54](https://arxiv.org/html/2612.18079v1#S5.SS2.p1.1)
- [S26] [5.2 Simulation benchmarks · 正文段落 55](https://arxiv.org/html/2612.18079v1#S5.I1.i1)
- [S27] [5.2 Simulation benchmarks · 正文段落 56](https://arxiv.org/html/2612.18079v1#S5.I1.i2)
- [S28] [5.2 Simulation benchmarks · 正文段落 57](https://arxiv.org/html/2612.18079v1#S5.I1.i3)
- [S29] [5.3 Real-world benchmark · 正文段落 62](https://arxiv.org/html/2612.18079v1#S5.SS3.p1.1)
- [S30] [5.3 Real-world benchmark · 正文段落 63](https://arxiv.org/html/2612.18079v1#S5.F6)
- [S31] [5.3.4 Results on the real-world benchmark · 正文段落 78](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p1.1)
- [S32] [5.3.4 Results on the real-world benchmark · 正文段落 79](https://arxiv.org/html/2612.18079v1#S5.SS3.SSS4.p2.1)
- [S33] [5.3.4 Results on the real-world benchmark · 正文段落 80](https://arxiv.org/html/2612.18079v1#S5.F7)
- [S34] [5.4 Ablation studies · 正文段落 81](https://arxiv.org/html/2612.18079v1#S5.SS4.p1.1)
- [S35] [5.4 Ablation studies · 正文段落 82](https://arxiv.org/html/2612.18079v1#S5.SS4.p2.1)
- [S36] [5.4 Ablation studies · 正文段落 83](https://arxiv.org/html/2612.18079v1#S5.SS4.p3.1)
- [S37] [7.1 Conclusion · 正文段落 88](https://arxiv.org/html/2612.18079v1#S7.SS1.p1.1)
- [S38] [7.2 Future work · 正文段落 89](https://arxiv.org/html/2612.18079v1#S7.SS2.p1.1)
- [S39] [Appendix A Results on simulation benchmarks · 正文段落 91](https://arxiv.org/html/2612.18079v1#A1.p1.1)
- [S40] [Appendix C Extended Experimental Results · 正文段落 119](https://arxiv.org/html/2612.18079v1#A3.F10)
- [S41] [C.1 Analysis of MVP-LAM v2 · 正文段落 120](https://arxiv.org/html/2612.18079v1#A3.SS1.SSS0.Px1.p1.1)
- [S42] [Appendix D Real-world evaluation · 正文段落 128](https://arxiv.org/html/2612.18079v1#A4.F14)
- [S43] [D.2 Evaluation protocol · 正文段落 133](https://arxiv.org/html/2612.18079v1#A4.SS2.SSS0.Px1.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/A Generalist via Latent Actions for Real-World Robot Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

To assist humans and perform tasks on their behalf, robots must be capable of reliable manipulation across diverse real-world environments. Although vision-language-action (VLA) models have shown promising results toward generalist robot manipulation, they require large-scale action-labeled data, which remain expensive to collect. We introduce GLA, a VLA model pretrained on 14.1k hours of heterogeneous videos using latent action supervision. To this end, we develop MVP-LAM v2, an extension of MVP-LAM that extracts effective training signals from heterogeneous videos. MVP-LAM v2 learns task-relevant and view-consistent latent actions in an unsupervised manner, which are used to jointly train GLA on latent action prediction and robot action prediction. Extensive experiments demonstrate that GLA achieves strong task-specific performance and improved generalization under out-of-distribution conditions. Notably, GLA also outperforms previously proposed generalist models in zero-shot evaluations on tasks and scenes unseen during training, without task-specific finetuning. We find that effective latent action supervision from MVP-LAM v2 and large-scale pretraining beyond robot demonstrations are key to GLA's strong generalization performance.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18079v1
- Authors: Jung Min Lee, Kyuhwan Shim, Dowon Kim, Jisung Kim, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Jungwoo Lee
- Published: 2026-12-11T07:18:56Z
- Age days: 3

</details>
