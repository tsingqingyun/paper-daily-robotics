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
url: "https://arxiv.org/abs/2612.38396"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 28
created: 2026-12-26
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation

> [!summary] 这篇论文到底做了什么（基于摘要）
> Driving-OPD 用同一个驾驶模型和同一批强化学习数据，训练出分别偏重安全和行驶进度的两个专家，再让一个学生模型学习双方的长处。产生分工的关键，是改变不同组候选轨迹的奖励差异在训练中起多大作用。

## 问题

端到端驾驶模型要直接生成未来轨迹，既要避免危险，也要在条件允许时向前行驶。现有强化学习后训练大多只优化一个策略，因而很难看出，训练算法处理奖励的方式是否会让模型更擅长某一类驾驶决策。尤其是不同场景下，候选轨迹之间的得分差距可能很不一样。

### 用一个例子理解

理解用例（非论文实验）：输入前方车辆临停、相邻车道有来车的道路画面。两位专家分别生成等待和择机绕行的轨迹，训练时依据场景中的表现选择教师，让学生学习合适的处理方式。部署时输入类似画面，由学生直接输出未来轨迹。

## 创新点或方法

常规 GRPO 会用组内奖励的标准差缩放相对得分。直观地说，同样高出组内平均分一点，在得分集中的组里可能得到更大的更新权重。作者沿这个环节分出两条训练路线，再根据专家的胜出幅度选择场景，把适合的教师监督交给学生。推理时，学生直接逐步生成轨迹，无需显式思维链或额外规划模块。

### 方法如何工作

1. 先用监督微调得到共同的驾驶策略，让后续两条训练路线从相同起点出发。
2. 对同一场景生成多条候选轨迹并计算奖励，得到组内得分差异，为比较缩放方式提供依据。
3. Dr.GRPO 去掉标准差归一化，得到偏安全的专家。VGS-GRPO 保留受控缩放，得到偏进度的专家。具体门控公式摘要未说明。
4. 根据专家胜出幅度筛选场景，再由双教师路由分配监督，让学生在自己生成的轨迹上学习。具体蒸馏目标摘要未说明。

### 必要术语

- 组内奖励标准差：衡量同组候选轨迹得分有多分散；本文改变它对训练更新幅度的影响。
- 行驶进度：车辆沿预定路线向前推进的程度；用来区分积极通行和过度等待。
- 在策略蒸馏（OPD）：学生先按自己的策略生成输出，再接受教师指导；本文用它整合两位驾驶专家。

## 证据

摘要报告，Driving-OPD 在 NAVSIM v1 上取得 92.8 PDMS，在 NAVSIM v2 上取得 91.4 EPDMS。两个版本使用不同指标，分数不能直接比较。摘要还报告了两种训练路线形成的不同偏好，但未给出单专家、普通 GRPO 和蒸馏后模型各自的安全与进度分项，无法据此量化整合收益。

## 局限

安全导向是作者观察到的相对偏好，不能据此认定模型在真实道路上更安全。我还会核查，当两位专家都表现一般时，路由机制是否依然要求学生模仿其中一位。

- **判断**：值得细读奖励缩放和双教师路由，尤其要看分项实验能否证明学生同时保留了两种长处。

## 研究关联

如果一项任务同时奖励谨慎和效率，值得先检查哪些场景在归一化后获得了更大更新权重。即便奖励公式保持不变，这一步也可能改变策略学到的行为。

### 下一步读哪里

先核查 VGS-GRPO 如何限制缩放幅度，再看场景胜负依据什么指标判定。最后对照单专家与学生的安全、进度分项，检查总体得分是否掩盖了某一项退步。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/Driving-OPD Learning Complementary Driving Experts with Reward Variance-Aware RL.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.38396v2 Announce Type: replace Abstract: Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups. Motivated by this, we introduce reward-variance-aware RL, which explores different treatments of variance-dependent scaling to induce complementary driving specializations. Specifically, Dr.GRPO removes standard-deviation normalization and yields a safety-oriented expert, while our Variance-Gated Scaling GRPO (VGS-GRPO) retains controlled variance-dependent scaling and produces a progress-oriented expert from the same base policy and RL data. Building on this finding, we propose Driving-OPD, a three-stage post training framework consisting of supervised fine-tuning (SFT), reward-variance-aware RL for complementary expert learning, and On-Policy Distillation (OPD) for expert integration. We use Win-Margin-Based Scenario Selection and Dual-Teacher Routing to improve multi-expert distillation by providing more effective expert-specific supervision. Without explicit Chain-of-Thought reasoning or additional planning modules, Driving-OPD directly generates trajectories autoregressively and achieves 92.8 PDMS on NAVSIM v1 and 91.4 EPDMS on NAVSIM v2, highlighting the strong post-training potential of autoregressive Driving VLAs.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.38396
- Authors: Zhiqi Xia, Yihuan Wang, Jinlong Hu, Yikang Zhou, Congliang Li, Junjie Yao, Chao Lu, Huanran Wang, Zhiyong Cui, Shunping Ji
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
