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
url: "https://arxiv.org/abs/2612.40075v1"
published: "2026-12-23T23:22:32Z"
age_days: 3
score: 32
created: 2026-12-27
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime

> [!summary] 这篇论文到底做了什么（基于摘要）
> QuickGameBench 让 AI 和人类玩同一批不能暂停的小游戏，测它们能否边看、边想、边操作。同一个模型换成实时视频交互后，得分接近原来的 34 倍，说明交互系统本身就能极大地影响表现。

## 问题

许多评测会在模型思考时冻结环境。模型即使花很久才决定往哪走，目标仍停在原地。现实中的机器人和实时软件没有这个便利。目标会移动，按键需要及时松开，操作失误后还要赶在下一次机会前纠正。传统评测很难暴露这些困难。

### 用一个例子理解

理解用例（非论文实验）：屏幕上有一只向右移动的篮子和一颗下落的球。智能体看到球的位置，估计它落地时篮子应在哪里，按住方向键移动，再根据新画面松键。若它思考太久，即使初始判断正确也会接空。

## 创新点或方法

作者用一组持续运行的浏览器游戏替换可暂停的交互环境，让人和 AI 通过相同的屏幕与控件操作。推理时，模型处理画面的时间也计入游戏时间，因此观察、决策和操作之间的延迟会直接影响成绩。另有一组训练实验，让开放模型在线玩游戏并通过 GRPO 更新，再分开测试练过和没练过的游戏。摘要未说明奖励设计及各系统的画面采样频率。

### 方法如何工作

1. 启动持续运行的游戏，把实时屏幕交给玩家，使观察本身带有时间约束。
2. 玩家通过统一控件行动，游戏同时继续推进，让迟到或持续过久的操作产生后果。
3. 记录成绩、通关情况和回放，结合具体失误判断困难出在哪里。
4. 让开放模型在线练习部分游戏，再测试未见游戏，检查练习所得能否迁移。

### 必要术语

- 交互系统（harness）：负责把画面送给模型、把模型输出变成操作的软件；它决定模型如何接收反馈和执行动作。
- 在线 GRPO：让模型实际尝试并根据一组尝试的相对奖励调整策略；这里用来检验游戏练习能否带来可迁移的能力。

## 证据

摘要报告，20 款游戏每款最长一分钟，18 个 AI 系统各玩每款 3 次，另有 5 名人类玩家。人类均分 0.793，通关率 72%。最佳系统 Skydive 使用 GPT-6.1 Terra，均分 0.605，通关 31/60 次。同一模型在回合式 Codex 系统中仅得 0.018。所有 API 和本地 GPU 系统得分均不超过 0.126，其中快速本地模型 Qwen4-35B-A3B 得 0.126，慢一些的 GPT-6.3 Astra 得 0.105。在线训练改善了练过的游戏表现，在独立留出的新游戏上未观察到迁移。摘要未给出分数计算公式。

## 局限

回放显示实时视频智能体仍会错过移动目标、按键过久或难以纠错。近 34 倍的差距来自整套交互系统的对比，单凭它还不能确定延迟贡献了多少。游戏成绩也不能直接换算成真机控制能力。

- **判断**：值得细读评测协议和失败回放，尤其适合用来检查自己的评测是否无意中替模型消除了时间压力。

## 研究关联

如果任务有明确的操作时机，我会先固定模型，分别测画面更新、决策和动作送达需要多久。这样才能判断下一笔算力该花在更强的推理上，还是更及时的反馈上。

### 下一步读哪里

先核查各系统能看到多少帧、能否在推理期间持续操作、按键时长由谁控制，再看分数如何合并不同游戏的进度，以及训练游戏与留出游戏是否共享操作技巧。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/QuickGameBench Benchmarking AI Systems That See, Think, and Act in Realtime.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Most AI benchmarks pause the environment while a model thinks, but real-world tasks such as robotics and live software run on a clock. We introduce QuickGameBench, a benchmark of 20 short browser games (at most one minute each) where humans and AI play through the same screen and controls without pausing. Across 18 AI systems (3 trials per game each) and a five-person human panel, a clear gap remains. Humans average 0.793 (clearing 72% of runs), while the strongest AI system, OpenAI's live-video desktop agent Skydive (GPT-6.1 Terra), reaches 0.605 (31/60 trials cleared), nearly 34x higher than the same model inside a turn-based Codex harness (0.018). Every API and local-GPU harness scores at most 0.126, with fast local open models without reasoning (Qwen4-35B-A3B at 0.126) beating slower frontier APIs (GPT-6.3 Astra at 0.105). Inspecting gameplay replays shows that even live-video agents struggle with hand-eye coordination, recovering from mistakes, timed action holds, and anticipating moving targets. Online GRPO post-training improves open models on the games they train on, but a clean held-out split shows no transfer to unseen games.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40075v1
- Authors: Hui Kang Tong, Thinh Nguyen, Nguyen Anh Nhat, Vincent, Nguyen, Sahil Dua
- Published: 2026-12-23T23:22:32Z
- Age days: 3

</details>
