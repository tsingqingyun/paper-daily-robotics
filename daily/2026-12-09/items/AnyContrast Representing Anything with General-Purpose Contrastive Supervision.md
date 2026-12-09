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
url: "https://arxiv.org/abs/2612.11604v1"
published: "2026-12-07T18:10:42Z"
age_days: 1
score: 35
created: 2026-12-09
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# AnyContrast: Representing Anything with General-Purpose Contrastive Supervision

> [!summary] 这篇论文到底做了什么（基于摘要）
> AnyContrast 用同一个按指令工作的嵌入模型做检索和提示内选项决策。训练时，它按任务的标签结构调整对比损失和负例采样，减少把合理答案错当成反例的机会。

## 问题

通用多模态嵌入模型已经能按指令检索，但摘要指出，现有模型往往为每个任务绑定一条固定指令，在不同基准和指令下表现不均。把更多任务混训还会遇到另一个问题：某个任务中，同批次的其他候选可以当反例；换到允许多个答案的任务，它们可能也满足查询。如果一律拉远这些候选，训练信号就会和任务要求冲突。

### 用一个例子理解

理解用例（非论文实验）。输入是一句“找出机器人打开柜门的片段”和一批视频。同批里若有两个不同角度拍摄的正确片段，训练就应避免仅因其中一个没有被指定为当前配对而把它推远。检索时，模型编码查询和各个视频，输出按匹配度排列的片段。

## 创新点或方法

AnyContrast 把原先统一处理的两件事交给任务本身决定：哪些样本适合当负例，以及损失怎样约束这些样本的表示。模型采用混合专家结构，并按任务指令工作。推理时，双编码器检索独立编码查询和候选，再按表示相似度找匹配项；Jev 式决策从提示列出的选项中作选择。摘要未说明专家如何路由，也未交代选项的具体打分方式。

### 方法如何工作

1. 用任务指令和标签结构判断哪些候选满足查询，因为任务之间对正确答案的定义会变。
2. 按任务选择对比损失和负例采样，让可能同样正确的候选少收到相互矛盾的训练信号。
3. 推理时按指令完成检索排序或提示内选项选择。摘要只说明到这两种任务形式。

### 必要术语

- 假负例：看似是反例、其实也满足查询的候选；本文按任务调节采样，以减少错误排斥。
- 双编码器：查询和候选各自编码，再比较表示；本文用它做检索。
- Jev 式决策：从提示列出的选项里作选择；本文将它纳入同一嵌入模型的任务范围。

## 证据

摘要给出 3800 万训练样本，并报告模型在 MMEB-V2/V3、MTEB 等检索基准，物体干预、机器人片段和掩码轨迹等细粒度检索任务，以及 JEVBench、MMLU-Pro、MMMU-Pro 等选项决策基准上达到当时最好或有竞争力的水平。摘要没有逐项分数、指标定义或具体对照模型，因此能看出评测覆盖面，无法量化各项领先幅度，也无法判断机器人相关检索结果能否迁移到闭环控制。

## 局限

摘要明确指出各任务的假负例比例不同。仍需核查它是否用改写或未见过的指令测试了所说的指令脆弱性，以及固定训练数据后，任务专用损失、采样和混合专家分别贡献多少。

- **判断**：值得读到训练目标和采样消融，尤其是当同一嵌入模型要混训单答案与多答案任务时。

## 研究关联

混训多个检索任务时，可以先抽查同批候选里有多少其实也满足查询。若错误负例集中在多答案任务，先改采样或损失规则就有明确依据，排查也能具体到哪类训练对在传递相反信号。

### 下一步读哪里

先查不同标签结构分别对应什么损失和负例规则，再看固定数据和模型后的采样消融。若关心指令泛化，查测试是否覆盖同义改写，以及训练时未出现的任务指令。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-09/AnyContrast Representing Anything with General-Purpose Contrastive Supervision.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Recent Universal Multimodal Embedding (UME) models have extended representation learning to diverse, instruction-following retrieval tasks. However, existing models still behave like specialists: they rely on a fixed instruction per task and perform well on certain benchmarks and instructions while lagging on others. We introduce AnyContrast, a general-purpose Mixture-of-Experts (MoE) embedder that, following the instruction of each task, unifies bi-encoder retrieval and Jev-style decision making (choosing among options listed in the prompt). Since tasks vary widely in label structure and in-batch false-negative rates, a single loss with uniform negative sampling is poorly suited to unified training; our task-dependent contrastive learning adapts both the loss and the negative sampling to each task's label structure. Trained on only 38M samples, AnyContrast achieves state-of-the-art or competitive results across a broad suite of benchmarks, including multimodal and text retrieval (MMEB-V2, MMEB-V3, MTEB, MVEB, RTEB, MRMR), world-model, vision-language-action (VLA) and fine-grained visual tasks (such as object-intervention, robot-episode and masklet retrieval), and Jev-style decision making (JEVBench, MMLU-Pro, MMMU-Pro).

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.11604v1
- Authors: Xuanming Cui, Shlok Kumar Mishra, Wentao Bao, Aashu Singh, Zihao Wang, Xiangjun Fan, Jun Xiao, Ser-Nam Lim, Jianpeng Cheng
- Published: 2026-12-07T18:10:42Z
- Age days: 1

</details>
