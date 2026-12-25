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
url: "https://arxiv.org/abs/2612.35592"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 51
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# Scaling Reinforcement Learning in World Models for Generalist Embodied Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> 机器人能不能先在自己预测的世界里大量练习，再去现实中完成没练过的任务？Scaling RL 用 Omni 模拟机器人行动后的画面，让 VLA 在里面反复试错，再用真机检验学到的能力。

## 问题

要让机器人适应新任务，需要它接触不同的物体布局、操作目标和行动后果。直接在现实中反复试错需要大量机器人交互，而换成世界模型又面临两个问题：模拟出来的后果是否可信，以及从哪里获得足够多样的练习任务。论文重点检验扩大这种模拟训练的规模，能否持续改善真机表现。

### 用一个例子理解

理解用例（非论文实验）：给机器人一张桌面照片，要求把杯子放到托盘里。系统改变杯子位置，生成多种起始场景。机器人尝试伸手，世界模型预测杯子被碰倒后的画面，奖励模型给出较低评价。经过多轮练习，再让机器人面对现实中另一种杯子布局。

## 创新点或方法

作者把原本需要机器人实际执行才能获得的下一步观察，交给微调后的 Omni 预测。训练世界模型时使用人类第一视角视频、UMI 记录和真机轨迹，让它根据历史画面和机器人动作生成多个视角的新画面。另一个关键改动是自动构造练习任务，从真实录像出发，用图像编辑改变初始场景，再通过模拟执行筛选候选任务。随后让 VLA 在这些场景中行动，VLM 判断表现，PPO 据此更新策略。真机测试检验训练后的策略，摘要未说明部署时是否仍调用世界模型。

### 方法如何工作

1. 用真实视频和操作记录训练 Omni，使它能预测给定动作之后机器人会看到什么。
2. 从机器人录像提取操作任务，编辑初始画面并模拟验证，得到可供练习的多样场景。
3. 让 VLA 根据预测画面继续选择动作，使前一步的后果影响下一步决策。
4. 用 VLM 评价模拟执行表现，通过 PPO 更新 VLA，再到未见过的真机任务上检验迁移。

### 必要术语

- 世界模型：预测行动会怎样改变环境的模型；本文用它提供下一步多视角观察。
- 闭环推演：每次行动后都根据新观察重新决策；让策略能够经历并处理自己造成的局面。
- PPO：根据奖励调整动作选择倾向的强化学习算法；本文用它更新机器人策略。
- VLM 奖励模型：能结合画面和语言作出评价的模型；为模拟练习提供学习反馈。

## 证据

据摘要，训练规模依次扩大到 16、64、256 和 1,024 个任务，初始场景达到 16,384 个。在 228 个未见过的真机任务上，成功率从强化学习前的 41.58% 升至 70.70%，各档扩规模均有改善。作者还报告指令遵循和执行速度改善，但未给出对应数值。这支持整套训练方案能迁移到该真机测试集。

## 局限

我最想核查的是各档训练是否控制了总交互次数和计算量。任务变多时，训练经验也可能同步增加，仅凭摘要无法分离两者的贡献。另一个风险是世界模型和奖励模型可能共同认可现实中不可行的动作，需要看真机失败案例。

- **判断**：值得深读任务构造、扩规模对照和真机评测，尤其适合想弄清世界模型何时能成为有效训练环境的读者。

## 研究关联

这里值得借鉴的是把任务多样性也当作训练规模的一部分。拥有世界模型后，除了增加每个任务的试错次数，还可以从真实场景出发系统地扩展练习内容，并用独立真机任务判断扩展是否有效。

### 下一步读哪里

先查世界模型如何验证候选任务，再看各规模对应的交互预算、奖励模型与人工判断的一致性，以及训练任务和真机测试任务按什么标准划分。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：51
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/Scaling Reinforcement Learning in World Models for Generalist Embodied Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.35592v2 Announce Type: replace Abstract: We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks. We begin by fine-tuning Omni, a pretrained unified multimodal model, on egocentric human video, UMI recordings, and real-robot trajectories to predict multi-view observations from visual histories and robot actions for closed-loop rollouts on novel tasks. To supply diverse training tasks at scale, we build an agent-driven task construction pipeline that grounds manipulation tasks in recorded robot videos, expands initial-scene diversity through image editing, and validates candidates via world-model rollouts. Across this task pool, our model-based RL system collects parallel rollouts in the world model and optimizes a vision-language-action (VLA) policy with PPO using feedback from a VLM reward model. Scaling from 16 to 64, 256, and 1,024 tasks with 16,384 initial scenes yields consistent gains on 228 unseen real-robot tasks, raising success from 41.58% before RL to 70.70%. Beyond higher success rates, RL improves instruction following and accelerates execution, making the VLA a more reliable low-level controller for long-horizon embodied agents.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.35592
- Authors: Zhilong Zhang, Yihao Sun, Longfei Li, Hao Luo, Da Peng, Yucheng Wang, Guanghao Li, Juncheng Mu, Heyuan Yao, Yang Yu, Ceyuan Yang, Qian Wang
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
