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
url: "https://arxiv.org/abs/2612.05650v1"
published: "2026-12-03T13:11:56Z"
age_days: 2
score: 35
created: 2026-12-06
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT

> [!summary] 这篇论文到底做了什么（基于摘要）
> SmolVLA PushT 研究用消费级 GPU 学一个窄任务时，小型预训练策略能省下什么。它发现 SmolVLA 在相同训练步数下领先，但按相同训练算力比较时，视觉编码器是否适配会改变结果。

## 问题

已有 VLA 成绩主要来自大算力、大数据和多任务评测。这篇问的是，在单一 PushT 任务上，小型预训练 VLA 相比从头训练的 Diffusion Policy，究竟能省示范、训练算力，还是推理时间。三种成本的计量单位不同，训练一次更新的成本也可能不同。

### 用一个例子理解

理解用例（非论文实验）：把桌面上的 T 形块推到目标轮廓里。给两种策略同一批示范和同一组测试起点，先按相同更新次数训练，再另做等算力比较，最后看哪种策略在相机图像加噪后仍能把方块推准。

## 创新点或方法

训练时，作者比较预训练 SmolVLA 和从头学动作的 Diffusion Policy，并分别对齐训练步数和训练算力。随后把默认冻结视觉编码器的 SmolVLA 与只适配视觉编码器的版本对照，检查让视觉表征适应任务后，正常表现及扰动下的表现怎样变化。推理时，作者测试像素噪声和移除训练指令，也给 Diffusion Policy 换用更短的 DDIM 采样过程，重新测每段动作的生成耗时。摘要未说明等算力的计算口径。

### 方法如何工作

1. 固定测试起点并重复训练，减少起点和随机种子对比较的干扰。
2. 分别对齐训练步数和算力，判断步数优势能否换成实际资源优势。
3. 调整视觉编码器的适配方式，再施加推理扰动，比较输入变化时策略能否继续完成任务。
4. 缩短 Diffusion Policy 的推理采样，重新测生成动作块的成本。

### 必要术语

- 视觉编码器：把图像变成策略可用的内部特征；本文比较冻结它与只适配它的效果。
- DDIM 采样：通过若干次去噪生成结果的方法；本文用它缩短 Diffusion Policy 生成动作块的过程。
- 动作块：一次预测的一段连续动作；论文按这个单位报告推理耗时。

## 证据

据摘要，PushT 用固定起点评估 100 回合，主要配置各有 3 个训练种子，并做配对显著性检验。等步数时 SmolVLA 成功率为 42%，Diffusion Policy 为 10%，前者所需示范也更少，摘要未给出示范数量。等算力时，Diffusion Policy 追平默认 SmolVLA。只适配视觉编码器后，SmolVLA 达到 68%，扰动下为 54%–61%，等算力时至少与对照持平。Diffusion Policy 用 10 步 DDIM 时，在笔记本 GPU 上每个动作块耗时 212 毫秒。摘要未给出检验统计量或对应采样设置的成功率。

## 局限

结论来自单一 PushT 设置。摘要未说明测试是否涉及真机，笔记本 GPU 的计时只反映动作生成耗时。视觉适配和采样配置都改变了比较结果，仍需核查各方法的算力折算和对应的速度与成功率。

- **判断**：值得读到训练预算与模型配置的对照，尤其适合用来检查自己的比较是否让两种策略承担了相同成本。

## 研究关联

在窄任务上评估预训练的回报，可以分开量示范量、训练成本和部署延迟。比较得越具体，越容易判断该投入标注预算、适配视觉编码器，还是调整动作采样。

### 下一步读哪里

查等算力如何计量、各扰动的强度及配对检验的结果。利用逐回合结果核对领先是否集中在某些起点，再查 10 步 DDIM 的耗时对应哪个成功率。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-06/When Does a Small VLA Pay Off A Controlled Study of SmolVLA and Diffusion Policy.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal training steps SmolVLA wins clearly (42% vs. 10% success) and needs fewer demonstrations. Its default recipe, however, keeps the vision encoder frozen: it collapses under pixel noise and without its training instruction, and at equal training compute Diffusion Policy matches it. Adapting only the vision encoder makes SmolVLA the most accurate and most robust policy in our study (68% success, 54-61% under perturbations) and at least as good as Diffusion Policy at equal compute. Conversely, Diffusion Policy's apparent inference cost disappears with a 10-step DDIM sampler (212 ms per action chunk on a laptop GPU). We release code, configurations and per-episode results.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.05650v1
- Authors: Aniello Raffaele Patrone
- Published: 2026-12-03T13:11:56Z
- Age days: 2

</details>
