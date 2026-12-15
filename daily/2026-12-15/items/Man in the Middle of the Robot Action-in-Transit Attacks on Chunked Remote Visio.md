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
url: "https://arxiv.org/abs/2612.17963v1"
published: "2026-12-11T04:25:43Z"
age_days: 3
score: 28
created: 2026-12-15
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference

> [!summary] 这篇论文到底做了什么（基于摘要）
> Action-in-Transit 研究远程 VLA 算好动作后，到机器人真正执行之前出现异常，会怎样影响任务。最值得注意的发现是，延迟导致的失败有很大一部分可能来自时间用完了，机器人本身仍然有能力完成动作。

## 问题

远程视觉语言动作模型通常一次发回一串动作，机器人执行一段时间后才得到下一次反馈。以往针对模型输入、权重或训练数据的研究，难以回答一个部署问题：即使模型预测正常，传输过程出现异常后，任务究竟是因为动作走偏而失败，还是因为等待占掉了执行时间？

### 用一个例子理解

理解用例（非论文实验）远程机器人接到把杯子放进柜子的指令。每次等待下一段动作时，任务计时仍在继续。第一次测试在柜门打开后就超时，第二次单独计算运动步数，观察它能否继续放杯。两次记录可以帮助区分超时和动作错误。

## 创新点或方法

作者把评测放在预测与执行之间，在 LIBERO 仿真中观察 SmolVLA 和 π₀ 遇到不同传输异常时的闭环表现。最关键的对照是改变等待时间的计入方式，分别限制总步数和实际运动步数，观察机器人得到足够运动机会后能否完成任务。作者还评估了机器人本地检查的及时性及跨策略适用性。这项工作主要研究推理和执行阶段，摘要未说明策略训练细节。

### 方法如何工作

1. 先记录策略正常执行时的完成情况，为判断传输异常造成的变化提供参照。
2. 在仿真闭环中评估动作传输异常，观察后续反馈能否帮助机器人继续完成任务。
3. 改变等待时间与运动步数的预算关系，检验失败中有多少可以通过恢复运动机会来解释。
4. 在独立回合和不同策略上评估本地检查，再观察异常被发现后任务能否恢复，区分发现问题与解决问题。

### 必要术语

- 动作片段：远程策略一次返回的连续多个动作，机器人执行期间可能暂时收不到新的策略反馈。
- 闭环评测：机器人执行动作后，变化的环境会影响下一次预测，因而能观察误差如何累积或恢复。
- 运动步数预算：允许机器人实际执行动作的步数，本文通过单独计算它来分析等待造成的影响。
- 校准：利用正常运行数据确定什么情况应被视为异常，本文考察这种判断对正常样本差异是否敏感。

## 证据

据摘要，核心评测保留了 1,210 个闭环回合。SmolVLA 在持续动作偏差下成功率从 0.87 降至 0.17。π₀ 在同步执行、总预算固定为 280 步且不计服务器计算时间时，每段等待 500 毫秒，成功率从 0.97 降至 0.20。若等待之外仍允许完成 280 个运动步，成功率回升至 0.90。这个对照支持时间预算是该设置下失败的重要原因。本地检查在两种策略上的表现也差异明显，标记异常后经原链路重新请求未改善任务完成率。

## 局限

作者明确指出，本地检查存在预警较晚、校准受异常正常回合影响、跨策略迁移较差等问题。实验来自 LIBERO 仿真，不能直接推断真实机器人在等待期间的物理状态变化。摘要还区分了传输延迟与内容异常所需的不同前提，两类风险不能混为一谈。

- **判断**：优先精读时间预算对照和失败分类，这部分能直接改进远程机器人评测，也最能解释为什么相同延迟会对应截然不同的成功率。

## 研究关联

评测远程机器人时，值得同时报告按墙钟时间计算的任务成功率，以及给足运动步数后的成功率。前者反映系统能否按时交付，后者帮助判断策略在等待之后还能不能把任务做对。两者相差很大时，优先排查调度和等待成本更有依据。

### 下一步读哪里

先核查等待时仿真如何推进、超时怎样判定，以及不计服务器计算时间的影响。再看闭环回合的保留标准、本地检查使用的独立测试集，以及检查发现异常时任务是否仍有恢复余地。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Man in the Middle of the Robot Action-in-Transit Attacks on Chunked Remote Visio.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Remote vision-language-action (VLA) inference transmits action chunks that robots execute before receiving further policy feedback, exposing control to interference between prediction and execution. Whereas prior VLA attacks target model inputs, weights or training data, we evaluate five action-in-transit attacks -- delay, selective holding, replay, bounded modification, and message dropping -- on SmolVLA and $π_0$ in LIBERO. The core evaluation comprises 1,210 retained closed-loop episodes, plus delay-budget and held-out detector experiments. We distinguish time-delay attacks available to an on-path adversary under transport layer security (TLS) from content attacks requiring an unprotected link or compromised server. A persistent bias constrained by per-coordinate training-action bounds reduced SmolVLA task success from 0.87 to 0.17. Under synchronous execution with a fixed 280-step budget and excluding server computation, a 500 ms per-chunk delay reduced $π_0$ success from 0.97 to 0.20; allowing 280 moving steps in addition to waiting increased success to 0.90. Within $π_0$, doubling the actions executed per chunk roughly doubled the tolerated delay. Robot-local checks detected replay and bounded bias in 29/30 and 24/30 held-out SmolVLA episodes but only 11/30 delayed episodes; early warning degraded, and calibration was sensitive to atypical clean runs. On $π_0$, the checks detected only 5/30 replay and 3/30 bias episodes, each after 5 cm of deviation. Rejecting flagged chunks and re-requesting over the same link did not improve task completion, suggesting recovery independent of the attacked link. These results distinguish deadline exhaustion from trajectory deviation and expose limitations in the timeliness, calibration robustness, and policy transferability of the evaluated robot-local checks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17963v1
- Authors: Yichiet Aun, Yu Liang Lai, Juan Meng, Shengbang Zhou, Fan Li, Jing Jie Tan
- Published: 2026-12-11T04:25:43Z
- Age days: 3

</details>
