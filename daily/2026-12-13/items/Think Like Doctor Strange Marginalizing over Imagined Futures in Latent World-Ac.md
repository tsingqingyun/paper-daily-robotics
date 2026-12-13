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
url: "https://arxiv.org/abs/2612.16972v1"
published: "2026-12-10T15:52:16Z"
age_days: 2
score: 29
created: 2026-12-13
concepts: ["世界模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> MIRAI 用不带动作标签的视频预训练，再用带动作标签的示教学会控制机器人。执行时它预测多个可能的未来，把每个未来转成潜在动作，选出与其他候选平均最接近的那个来生成连续控制指令。

## 问题

靠预测未来来控制机械臂时，只采一个未来会让预测偏差直接传到后续动作。训练也有数据瓶颈，采集带控制记录的示教成本高，而先从普通视频提取伪动作、再交给另一种表示空间里的模型学习，还要解决两种表示如何对齐的问题 [S3](https://arxiv.org/html/2612.16972v1#S1.p1.1) [S4](https://arxiv.org/html/2612.16972v1#S1.p2.1) [S5](https://arxiv.org/html/2612.16972v1#S1.p3.1)。

### 用一个例子理解

理解用例（非论文实验）。输入当前画面和“把积木放进右侧格子”。模型预测几种手臂接近积木的未来，用逆动力学把每种未来变成动作码，选出平均距离最小的候选，再输出一小段机械臂控制指令。

## 创新点或方法

MIRAI 让视频世界模型与潜在动作模型使用同一个冻结 VAE 的视频表示。预训练时用约 1,400 小时无动作标签的视频联合学习，一支网络从前后状态推断离散动作码，另一支用动作码重建未来。随后用带标签示教微调视频模型并训练动作头，保留冻结的潜在动作模型。推理时，从同一观测和指令采样多个未来，把它们各自转换成潜在动作，按嵌入距离选择最有代表性的样本，再把该动作码及对应未来一起交给动作头 [S6](https://arxiv.org/html/2612.16972v1#S1.p4.1)[S11](https://arxiv.org/html/2612.16972v1#S3.F2)[S16](https://arxiv.org/html/2612.16972v1#S3.SS2.p2.1)[S19](https://arxiv.org/html/2612.16972v1#S3.SS3.p1.1)[S21](https://arxiv.org/html/2612.16972v1#S3.SS4.p1.1) [S22](https://arxiv.org/html/2612.16972v1#S3.SS4.SSS0.Px1.p1.1) [S23](https://arxiv.org/html/2612.16972v1#Thmtheorem1.p1.1) [S24](https://arxiv.org/html/2612.16972v1#S4.p1.1)。

### 方法如何工作

1. 把视频压进共同的 VAE 表示，再用前后帧推断一个离散码，靠能否重建未来约束它保留运动信息。
2. 用带控制标签的示教学动作头，让它把当前观测、未来和动作码转成机器人能执行的命令。
3. 推理时采样多个未来，并用冻结的逆动力学模型把它们转成可比较的潜在动作。
4. 选出到其余候选平均距离最小的实际样本，把它及其对应未来送入动作头，生成一段控制指令。

### 必要术语

- 潜在动作：描述前后状态变化的紧凑编码；本文先从视频学习它，再用它比较不同未来对应的动作。
- 逆动力学模型：从变化前后的状态推断中间动作；本文用同一个模型把每个预测未来变成动作码。
- 最小贝叶斯风险解码：按指定损失选平均代价最低的候选；本文用潜在动作嵌入的距离作为损失。
- 动作块：连续多个时刻的控制命令；本文由动作头一次生成一小段。

## 证据

仿真 LIBERO 四套任务平均成功率为 98.8%，对比 π₀.₅ 的 96.9% 和 LingBot-VA 的 98.5% [S26](https://arxiv.org/html/2612.16972v1#S4.T1) [S27](https://arxiv.org/html/2612.16972v1#S4.T1.8)。无需额外微调的 LIBERO-Plus 达 79.3%，十个未来比单未来提高 1.6 个百分点 [S28](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px2.p1.1) [S29](https://arxiv.org/html/2612.16972v1#S4.T2) [S30](https://arxiv.org/html/2612.16972v1#S4.T2.11)。CALVIN ABC→D 中，多未来把平均连续完成数从 3.73 提到 4.34，VPP 为 4.33 [S1](https://arxiv.org/html/2612.16972v1#abstract1.1)[S32](https://arxiv.org/html/2612.16972v1#S4.T3) [S33](https://arxiv.org/html/2612.16972v1#S4.T3.8.1)。摘要还报告 PiPER 机械臂六项操作平均成功率 85.0% [S7](https://arxiv.org/html/2612.16972v1#S1.p6.1)[S34](https://arxiv.org/html/2612.16972v1#S4.SS2.p1.1)，节选未提供逐项真机基线。单未来对照直接检验了多采样的收益，跨模型排名则反映整套系统的表现。

## 局限

作者指出，每段动作的推理从单未来的 0.85 秒增至十个未来的 5.1 秒 [S41](https://arxiv.org/html/2612.16972v1#S5.p1.1)，背景变化仍是弱项 [S28](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px2.p1.1)。我会核查当候选分成几簇、分别代表不同可行策略时，嵌入距离最居中的样本是否仍适合执行。这个距离衡量候选间的一致性，物理执行质量还要靠任务结果检验。

- **判断**：值得精读推理时的候选选择与单未来对照，尤其是 CALVIN 的收益能否抵得上实际控制周期里的延迟。

## 研究关联

如果视觉上的多个合理未来对应相近的下一步动作，可以先把未来投影到动作空间，再看哪些动作彼此一致。这样既容许画面细节不同，又能减少一次异常预测对控制的影响。它尤其适合能容忍额外推理时间的决策。

### 下一步读哪里

顺着 [S19](https://arxiv.org/html/2612.16972v1#S3.SS3.p1.1) [S20](https://arxiv.org/html/2612.16972v1#S3.SS3.p3.1) [S21](https://arxiv.org/html/2612.16972v1#S3.SS4.p1.1) [S22](https://arxiv.org/html/2612.16972v1#S3.SS4.SSS0.Px1.p1.1) [S23](https://arxiv.org/html/2612.16972v1#Thmtheorem1.p1.1) 核查被选中的未来如何与动作码一起进入动作头。再用 [S28](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px2.p1.1)[S31](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px3.p1.1) [S32](https://arxiv.org/html/2612.16972v1#S4.T3) [S33](https://arxiv.org/html/2612.16972v1#S4.T3.8.1)[S41](https://arxiv.org/html/2612.16972v1#S5.p1.1) 对照不同采样数的延迟、扰动下的收益，以及任务链后半段的表现。

- **概念**：世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：29
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.16972v1
- 获取时间：2026-12-13T00:13:28.873720+00:00
- [S1] [Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models · 正文段落 1](https://arxiv.org/html/2612.16972v1#abstract1.1)
- [S2] [Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models · 正文段落 2](https://arxiv.org/html/2612.16972v1#S0.F1)
- [S3] [1 Introduction · 正文段落 3](https://arxiv.org/html/2612.16972v1#S1.p1.1)
- [S4] [1 Introduction · 正文段落 4](https://arxiv.org/html/2612.16972v1#S1.p2.1)
- [S5] [1 Introduction · 正文段落 5](https://arxiv.org/html/2612.16972v1#S1.p3.1)
- [S6] [1 Introduction · 正文段落 6](https://arxiv.org/html/2612.16972v1#S1.p4.1)
- [S7] [1 Introduction · 正文段落 8](https://arxiv.org/html/2612.16972v1#S1.p6.1)
- [S8] [1 Introduction · 正文段落 9](https://arxiv.org/html/2612.16972v1#S1.p7.1)
- [S9] [World-action models · 正文段落 10](https://arxiv.org/html/2612.16972v1#S2.SS0.SSS0.Px1.p1.1)
- [S10] [Latent action pretraining · 正文段落 11](https://arxiv.org/html/2612.16972v1#S2.SS0.SSS0.Px2.p1.1)
- [S11] [3 Method · 正文段落 12](https://arxiv.org/html/2612.16972v1#S3.F2)
- [S12] [3.1 Problem Formulation · 正文段落 13](https://arxiv.org/html/2612.16972v1#S3.SS1.p1.1)
- [S13] [3.1 Problem Formulation · 正文段落 15](https://arxiv.org/html/2612.16972v1#S3.SS1.p1.2)
- [S14] [3.1 Problem Formulation · 正文段落 16](https://arxiv.org/html/2612.16972v1#S3.SS1.p2.1)
- [S15] [3.2 Stage 1: Latent Action Pretraining · 正文段落 17](https://arxiv.org/html/2612.16972v1#S3.SS2.p1.1)
- [S16] [3.2 Stage 1: Latent Action Pretraining · 正文段落 18](https://arxiv.org/html/2612.16972v1#S3.SS2.p2.1)
- [S17] [3.2 Stage 1: Latent Action Pretraining · 正文段落 19](https://arxiv.org/html/2612.16972v1#S3.E4)
- [S18] [3.2 Stage 1: Latent Action Pretraining · 正文段落 20](https://arxiv.org/html/2612.16972v1#S3.SS2.p2.2)
- [S19] [3.3 Stage 2: Action Fine-tuning · 正文段落 27](https://arxiv.org/html/2612.16972v1#S3.SS3.p1.1)
- [S20] [3.3 Stage 2: Action Fine-tuning · 正文段落 29](https://arxiv.org/html/2612.16972v1#S3.SS3.p3.1)
- [S21] [3.4 Test-time Future Marginalization · 正文段落 33](https://arxiv.org/html/2612.16972v1#S3.SS4.p1.1)
- [S22] [Minimum Bayes Risk decoding · 正文段落 39](https://arxiv.org/html/2612.16972v1#S3.SS4.SSS0.Px1.p1.1)
- [S23] [Minimum Bayes Risk decoding · 正文段落 40](https://arxiv.org/html/2612.16972v1#Thmtheorem1.p1.1)
- [S24] [4 Experiments · 正文段落 48](https://arxiv.org/html/2612.16972v1#S4.p1.1)
- [S25] [Main results on LIBERO · 正文段落 50](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px1.p1.1)
- [S26] [Main results on LIBERO · 正文段落 51](https://arxiv.org/html/2612.16972v1#S4.T1)
- [S27] [Main results on LIBERO · 正文段落 52](https://arxiv.org/html/2612.16972v1#S4.T1.8)
- [S28] [Zero-shot results on LIBERO-plus · 正文段落 53](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px2.p1.1)
- [S29] [Zero-shot results on LIBERO-plus · 正文段落 54](https://arxiv.org/html/2612.16972v1#S4.T2)
- [S30] [Zero-shot results on LIBERO-plus · 正文段落 55](https://arxiv.org/html/2612.16972v1#S4.T2.11)
- [S31] [Main results on CALVIN ABC \rightarrow D · 正文段落 56](https://arxiv.org/html/2612.16972v1#S4.SS1.SSS0.Px3.p1.1)
- [S32] [Main results on CALVIN ABC \rightarrow D · 正文段落 57](https://arxiv.org/html/2612.16972v1#S4.T3)
- [S33] [Main results on CALVIN ABC \rightarrow D · 正文段落 58](https://arxiv.org/html/2612.16972v1#S4.T3.8.1)
- [S34] [4.2 Real-World Experiments · 正文段落 59](https://arxiv.org/html/2612.16972v1#S4.SS2.p1.1)
- [S35] [4.2 Real-World Experiments · 正文段落 60](https://arxiv.org/html/2612.16972v1#S4.F3.fig1.1)
- [S36] [4.2 Real-World Experiments · 正文段落 61](https://arxiv.org/html/2612.16972v1#S4.F3.sf1)
- [S37] [4.2 Real-World Experiments · 正文段落 62](https://arxiv.org/html/2612.16972v1#S4.F3.sf2)
- [S38] [4.2 Real-World Experiments · 正文段落 63](https://arxiv.org/html/2612.16972v1#S4.F3.sf3)
- [S39] [4.2 Real-World Experiments · 正文段落 64](https://arxiv.org/html/2612.16972v1#S4.F3.fig2.1)
- [S40] [4.2 Real-World Experiments · 正文段落 65](https://arxiv.org/html/2612.16972v1#S4.F3.sf4)
- [S41] [5 Conclusion, Limitations, and Future Work · 正文段落 82](https://arxiv.org/html/2612.16972v1#S5.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/Think Like Doctor Strange Marginalizing over Imagined Futures in Latent World-Ac.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

World-action models (WAMs), which predict futures to guide robot control, mostly rely on extensive action supervision and condition action prediction on a single sampled future that is vulnerable to errors. We introduce MIRAI, a latent WAM that marginalizes over multiple latent futures for action prediction and is pretrained in a self-supervised way on about 1,400 hours of video without using action labels. Specifically, MIRAI consists of a latent action model and a video world model, which are jointly trained for future reconstruction in the latent VAE space. Moreover, we propose a test-time future marginalization scheme based on the Minimum Bayes Risk decoding for estimating the marginal latent action distribution. MIRAI achieves an average success rate of 98.8% on LIBERO, outperforming leading baselines such as $π_{0.5}$ and LingBot-VA, and attains success rates of 79.3% on LIBERO-Plus and 85.0% in real-world manipulation. On CALVIN ABC-D, future marginalization increases the average number of completed consecutive tasks from 3.73 to 4.34.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16972v1
- Authors: Jiayi Zhou, Zuntao Liu, Xiuying Wang, Sifeng Shang, Chenyu Lin, Kaiyang Zhou
- Published: 2026-12-10T15:52:16Z
- Age days: 2

</details>
