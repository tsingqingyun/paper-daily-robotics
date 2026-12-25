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
url: "https://arxiv.org/abs/2612.19947"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 35
created: 2026-12-25
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人把东西放对后，可能又伸手把它碰倒。Knowing When to Stop 给冻结的操作策略加了一个停止判断器，让它预测现在停手并保持一段时间后，任务是否仍然成功。

## 问题

许多仿真基准一检测到成功就结束回合，因此机器人只需在某个瞬间达到目标。实际执行还需要判断什么时候收手。作者关掉自动结束后发现，策略即使已经维持了一段时间的成功，也可能被后续动作带回失败状态，单纯过滤短暂成功难以解决这个问题。

### 用一个例子理解

理解用例（非论文实验）机械臂把积木放上底座，当前画面已经满足目标，但积木仍在倾斜。判断器估计此刻停手后积木可能倒下，于是允许策略继续调整。等积木放稳，判断器触发停止，随后检查积木能否留在底座上。

## 创新点或方法

作者保留原策略的参数，复用它生成动作时已经算出的隐藏状态，训练一个轻量判断器。训练标签取决于此刻停手并保持 30 步后目标是否仍然满足，从而把物体可能滑落等后果纳入判断。随后用 Learn-then-Test 在 5% 风险预算下校准停止规则。推理时，判断器随动作生成一起运行，达到校准条件就停手，无需再运行一次 Transformer。摘要称判断器在 CPU 上耗时低于 0.1 毫秒。

### 方法如何工作

1. 取消模拟器的成功即终止设置，继续执行，以观察任务达成后是否又被破坏。
2. 为候选停止时刻取得保持一段时间后的结果，让判断器学会识别可以稳定停手的状态。
3. 冻结原策略，用生成动作时的隐藏状态训练判断器，减少部署时的额外计算。
4. 根据校准数据筛选符合风险预算的停止规则，控制过早停手的代价。
5. 在线决定继续操作还是停手，再用保持后的任务状态评价决策。

### 必要术语

- 目标保持率：到指定时刻仍满足任务目标的回合比例；本文用它衡量已取得的成功能否保住。
- 隐藏状态：策略生成动作时内部已经算出的特征；本文复用它们判断是否该停手。
- Learn-then-Test：利用校准数据对候选规则进行统计检验；本文用它选择符合所设风险预算的停止规则。

## 证据

摘要报告了四个预训练策略、90 项仿真任务。Meta-World MT50 上，SmolVLA 有 52.6% 的回合曾成功，到标准时限仍成功的只有 26.8%。标准时限闭环测试中，保守校准把保持后成功率从 26.5% 提至 35.6%，挽救 92 个回合，代价是一次过早停止导致的失败，执行时间缩短 20.3%。按反事实损害校准后，成功率达 39.8%。同样采用保守校准，预测保持结果比预测即时成功高 2.9–4.9 个百分点。LIBERO 上三个策略的保持率提高 0.9–3.5 个百分点，执行时间缩短 29.9%–35.8%。

## 局限

这些是仿真闭环结果，不能直接当作真机上的停止可靠性。5% 是校准所针对的风险预算，具体约束哪一种错误、在任务分布变化后是否仍成立，要查看风险定义和校准条件。

- **判断**：建议精读评测协议与保持结果的标签设计，即使不采用停止判断器，这套评测也能揭示常规成功率漏掉的失败。

## 研究关联

评估操作策略时，值得同时记录曾经成功、结束时仍成功和停手后仍成功。这三项能帮助判断，下一步该改进操作能力、停止时机，还是物体放置的稳定性。

### 下一步读哪里

先核对曾经成功、时限结束成功和保持后成功的计分时刻，尤其留意 26.8% 与 26.5% 对应的不同指标。再查两种风险如何定义、保持期间如何控制机械臂，以及未见任务是否使用独立校准数据。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Knowing When to Stop Risk-Controlled Internal Stopping for Vision-Language-Actio.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.19947v2 Announce Type: replace Abstract: A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On LIBERO, the gap between goal attainment and retention reaches 12.0-15.1 percentage points (pp) for pi0.5, pi0, and OpenVLA-OFT at twice the standard horizon. Success lasting fewer than 10 consecutive steps accounts for only 1-6% of these regressions. We introduce risk-controlled internal stopping for frozen VLAs. A lightweight head reuses hidden states computed during action generation to predict whether the goal will remain satisfied after a 30-step physical hold. It requires no extra Transformer forward pass and runs in under 0.1 ms on CPU. We calibrate the stopping rule with Learn-then-Test at a 5% risk budget. In live closed-loop trials at the standard Meta-World horizon, conservative calibration raises post-hold success from 26.5% to 35.6%, rescuing 92 episodes at the cost of one premature-stop failure and reducing rollout time by 20.3%. Calibrating for counterfactual harm raises success to 39.8% and reduces rollout time by 32.2%. On LIBERO, stopping improves retention by 0.9-3.5 pp and cuts rollout time by 29.9-35.8% across all three policies at the standard horizon. Under conservative calibration on Meta-World, training on hold outcomes outperforms an otherwise identical instantaneous-success classifier by 2.9-4.9 pp. On unseen tasks, retention improves by 3.9-5.1 pp across all four policy-benchmark pairs. On seen LIBERO tasks, 28 paired comparisons detect no significant retention difference between frozen-policy stopping and LoRA stop fine-tuning.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.19947
- Authors: Zerui Yang, Quan Xue, Weikang Guo, Haolin Ruan, Chaorui Zhang, Xiyuan Wang, Xueyan Niu, Guangcheng Song, Weixi Zhang, Wei Han, Bo Bai
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
