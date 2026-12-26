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
url: "https://arxiv.org/abs/2612.40075"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 32
created: 2026-12-26
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime

> [!summary] 这篇论文到底做了什么（基于摘要）
> QuickGameBench 让人和 AI 玩同样的浏览器小游戏，AI 思考时游戏照常运行。这样就能看出，一个模型即使知道下一步该做什么，能不能赶在机会消失前做出来。

## 问题

许多智能体评测允许模型看完一帧画面，花时间推理，再执行动作。这会掩盖一个关键困难：等模型决定点击时，目标可能已经移走。实时任务还要求智能体控制按键持续时间、发现偏差并及时补救，单看每次决策是否合理很难测出这些能力。

### 用一个例子理解

理解用例（非论文实验）：屏幕上有个向右移动的篮子，智能体要让小球落进去。它根据连续画面估计篮子将到达的位置，提前松开按键让球下落，再根据落点偏差调整下一次释放时机。

## 创新点或方法

作者把时间压力保留在评测中，让人和 AI 通过相同的屏幕与控件操作游戏，并比较实时视频、回合式接口、本地模型和远程 API 等运行方式。测试时环境持续变化，观察和执行的延迟都会影响得分。训练是另一项实验，作者让开放模型在线玩游戏，用 GRPO 做后训练，再分开检查练过和没练过的游戏。摘要未说明奖励设计和各接口的采样频率。

### 方法如何工作

1. 向人和 AI 展示同一游戏画面并开放相同控件，让双方通过可见信息判断局势。
2. 模型处理画面期间游戏继续运行，因此动作生效时的局面可能已经变化。
3. 把动作送入游戏，再观察新画面，检验智能体能否根据执行结果及时纠错。
4. 汇总得分与通关情况，结合回放定位失误，再用留出游戏检查后训练学到的技能能否复用。

### 必要术语

- 交互接口（harness）：负责把画面交给模型、把动作送回游戏的软件；它决定模型能以什么节奏参与游戏。
- 在线 GRPO：根据实际尝试所得的相对奖励更新策略的训练方法；这里用来检验反复练习能否带来跨游戏收益。

## 证据

据摘要，基准含 20 款游戏，每局最长 1 分钟，18 个 AI 系统每款各试 3 次，另有 5 名人类参与。人类均分 0.793，通关率 72%。最强系统 Skydive 均分 0.605，通关 31/60 局，同一模型放进回合式 Codex 接口仅得 0.018。快速本地 Qwen4 得 0.126，超过较慢的 GPT-6.3 Astra API 的 0.105。在线训练改善了练过的游戏成绩，在严格留出的新游戏上未见迁移。

## 局限

作者从回放中观察到追踪移动目标、按住按键和失误恢复等困难。近 34 倍的分差来自整套交互方式的变化，单凭这组结果无法确定延迟贡献了多少。小游戏成绩也不能直接预测真机控制表现。

- **判断**：值得细读同模型跨接口对照和失败回放，它们最能解释为什么离线决策能力很难直接换算成实时表现。

## 研究关联

评估实时智能体时，值得用同一模型更换交互接口，同时记录画面到达、决策完成和动作生效的时间。这样才能排查失败究竟发生在看见目标、选动作，还是把动作送出去的环节。

### 下一步读哪里

先核查不同接口能看到多少帧、能否持续按键、动作何时生效，再看各游戏如何归一化计分，以及留出游戏与训练游戏是否共享操作机制。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/QuickGameBench Benchmarking AI Systems That See, Think, and Act in Realtime.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.40075v1 Announce Type: cross Abstract: Most AI benchmarks pause the environment while a model thinks, but real-world tasks such as robotics and live software run on a clock. We introduce QuickGameBench, a benchmark of 20 short browser games (at most one minute each) where humans and AI play through the same screen and controls without pausing. Across 18 AI systems (3 trials per game each) and a five-person human panel, a clear gap remains. Humans average 0.793 (clearing 72% of runs), while the strongest AI system, OpenAI's live-video desktop agent Skydive (GPT-6.1 Terra), reaches 0.605 (31/60 trials cleared), nearly 34x higher than the same model inside a turn-based Codex harness (0.018). Every API and local-GPU harness scores at most 0.126, with fast local open models without reasoning (Qwen4-35B-A3B at 0.126) beating slower frontier APIs (GPT-6.3 Astra at 0.105). Inspecting gameplay replays shows that even live-video agents struggle with hand-eye coordination, recovering from mistakes, timed action holds, and anticipating moving targets. Online GRPO post-training improves open models on the games they train on, but a clean held-out split shows no transfer to unseen games.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40075
- Authors: Hui Kang Tong (Huy), Thinh Nguyen (Huy), Nguyen Anh Nhat (Huy), Vincent (Huy), Nguyen, Sahil Dua
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
