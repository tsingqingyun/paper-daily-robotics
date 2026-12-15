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
url: "https://arxiv.org/abs/2612.18403v1"
published: "2026-12-11T12:06:19Z"
age_days: 3
score: 28
created: 2026-12-15
concepts: ["智能体 Agent", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# WorldMemory: Unifying Recall and Prediction in World Action Models

> [!summary] 这篇论文到底做了什么（基于摘要）
> WorldMemory 让机器人在学习预测未来时，还得靠同一份记忆还原过去的视频。这样，即使某件事暂时不影响眼前动作，模型也有理由把它记到后面。

## 问题

长程操作中，机器人可能先看到一个决定最终动作的线索，随后连续完成许多与线索无关的步骤。普通世界动作模型即使把这些步骤的场景变化预测得很准，也可能逐渐丢掉线索。等到两个看起来几乎一样的场景需要不同动作时，仅凭当前画面已经无法判断该选哪个。

### 用一个例子理解

理解用例（非论文实验）机器人看见工作人员把钥匙放进左盒，随后盖好两个相同的盒子，再整理桌面。它持续更新记忆，等收到取钥匙的指令时，结合眼前的两个盒子和保留的历史信息，选择打开左盒。

## 创新点或方法

如果训练只要求预测接下来会发生什么，记忆里丢掉一段暂时无用的历史，模型可能照样答对。WorldMemory 让同一个视觉扩散 Transformer（World DiT）根据新观察反复更新记忆，训练时既用它预测未来，也要求它重建过去不同时间的视频片段。过去的真实画面因此能直接检验记忆保留了什么。推理时只读取固定数量的记忆 token，就能预测场景并生成动作，无须额外发起回忆请求。

### 方法如何工作

1. 把当前观察写入已有记忆，使新状态同时携带眼前画面与部分历史信息。
2. 训练时用更新后的记忆预测未来场景，让它保留与接下来操作有关的信息。
3. 再从同一份记忆重建不同时刻的过去视频，用真实片段检验哪些历史内容已经丢失。
4. 部署时持续更新并读取固定数量的记忆 token，直接输出未来场景预测和动作，避免每一步都重新处理整段历史。

### 必要术语

- 世界动作模型（WAM）：同时生成机器人动作并预测动作会怎样改变场景，本文在其中加入持续更新的记忆。
- 递归更新：每次把旧记忆和新观察合起来形成下一份记忆，使历史信息能够跨步骤传递。
- 记忆 token：承载历史信息的一组向量，本文固定每次读取的数量，以控制历史处理成本。
- 视频重建：根据记忆还原曾经看到的画面，训练时用来检验过去的信息是否仍然可用。

## 证据

据摘要，作者使用约 3,500 小时机器人操作轨迹进行记忆预训练。在 RMBench 和 RoboMemArena 上，任务成功率分别为 86.67% 和 82.46%，均超过各自最强基线，但摘要未给出基线名称、分数及两套基准的具体环境。另在 4 项真实操作任务中，平均成功率为 70.83%，比最强基线高 30 个百分点。这支持整体方案在所测任务中有效，尚无法单独算出回忆训练贡献了多少。

## 局限

固定数量的记忆 token 限制了每次决策处理历史的成本，但容量仍然有限。我会核查随着干扰步骤增加，模型能否保留短暂出现的小物体等关键细节，以及重建画面更准确是否确实带来更好的延迟决策。

- **判断**：值得精读记忆更新和消融实验，最有启发的是给记忆增加独立的训练目标，让遗忘在影响动作之前就能被发现。

## 研究关联

如果某条信息只在很久以后才有用，可以让模型在中间阶段也接受一次与这条信息有关的检验。这里尤其值得借鉴的是，旧视频本身就能提供监督，无须等到任务最终失败，才知道记忆可能出了问题。

### 下一步读哪里

先查过去片段如何抽取、怎样指定要还原的时间点，再找控制预训练数据量后移除回忆目标的对照。最后看成功率是否按记忆间隔和干扰强度分别报告。

- **概念**：智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/WorldMemory Unifying Recall and Prediction in World Action Models.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

World action models (WAMs) generate robot actions while predicting how these actions will change the scene. Nearly identical scenes may call for very different actions depending on what happened earlier. In long-horizon manipulation, a robot may need to keep an event in memory to choose the right action many steps later. During the intervening steps, a WAM can accurately predict scene changes and act correctly yet fail to retain the information needed for that decision. To address this problem, we introduce WorldMemory, an efficient WAM with native memory, in which a single visual diffusion transformer (World DiT) unifies historical recall and future prediction. The World DiT updates its memory recurrently based on the current observation. During training, it uses the same memory to predict future scenes and reconstruct video clips from different points in the past. Past observations thus provide direct supervision for memory updates, helping to reduce forgetting over long interactions. We also use roughly 3,500 hours of diverse robot manipulation trajectories for memory pretraining. At inference, the model reads a fixed number of memory tokens to predict future scenes and generate actions without recall queries, so the cost of processing history per decision does not grow with trajectory length. WorldMemory achieves task success rates of 86.67% on RMBench and 82.46% on RoboMemArena, surpassing the strongest baseline on each benchmark. Across four real-world manipulation tasks, it achieves a mean success rate of 70.83%, outperforming the strongest baseline by 30 percentage points. Project page: https://worldmemory-anonymous.github.io/

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18403v1
- Authors: Jiahao Liu, Yupeng Zheng, Chaoyue Li, Yuhang Zheng, Zhongpu Xia, Haoran Li, Dongbin Zhao
- Published: 2026-12-11T12:06:19Z
- Age days: 3

</details>
