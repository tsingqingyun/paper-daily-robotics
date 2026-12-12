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
url: "https://arxiv.org/abs/2612.16912v1"
published: "2026-12-10T15:17:10Z"
age_days: 1
score: 31
created: 2026-12-12
concepts: ["智能体 Agent", "机器人学习", "具身智能评测与基准"]
---

# CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies

> [!summary] 这篇论文到底做了什么（基于摘要）
> CodeScaff 把编码代理写出的控制程序用作强化学习的起点。教师从脚本曾经走对的中间状态继续探索，只在价值评估看好脚本动作时跟随它，再把示范和纠错交给视觉运动学生。

## 问题

编码代理能写出一套抓取和搬运动作，但脚本通常依赖准确的物体位姿。抓取打滑或目标被碰偏后，原先算好的动作可能继续朝错误位置执行。论文要保留脚本里已经有效的操作经验，同时训练一个能根据新画面调整的控制策略。

### 用一个例子理解

理解用例（非论文实验）。脚本偶尔能把环送到挂钩前，系统便保存这类中间状态。若环发生摆动，教师比较继续按脚本推送和先调整姿态的预测回报。学生根据相机画面练习，在自己把环送偏时接收教师给出的修正动作，部署后直接输出挂环动作。

## 创新点或方法

CodeScaff 先从脚本成功执行的中途状态启动教师训练，让教师有机会练到任务后半段。教师每次比较脚本动作和自己动作的预测回报，只有脚本动作得分更高才模仿它。随后，视觉运动学生既学习教师示范，也在自己实际访问的状态上接收教师纠正，接触单靠示范难以覆盖的偏差。最终把学生部署到移动双臂机器人，无需追加训练。摘要未说明教师的观测权限、回报设计或学生采集纠错数据的频率。

### 方法如何工作

1. 运行编码代理写出的程序，从成功轨迹中保存中间状态，让教师能直接练习任务的不同阶段。
2. 对脚本动作和教师动作估计未来回报，仅在前者更高时跟随脚本，保留尝试更好动作的空间。
3. 先用教师示范训练学生，再在学生走到的状态上收集教师修正，让训练覆盖学生自己的偏差。
4. 将训练好的视觉运动学生部署到移动双臂机器人，由它根据当前观察输出动作。

### 必要术语

- 评论家（critic）：预测状态下采取某个动作可获得多少未来回报的模型；本文用它判断何时跟随脚本。
- 行为克隆：从已有示范学习在给定观察下采取什么动作；本文将仅使用这类训练的学生作为真机对照。
- 物理随机化：在仿真中改变物理条件；本文在这类变化下评估教师和原始程序。

## 证据

据摘要，在加入物理随机化的十项仿真任务上，学习得到的教师平均成功率为 95.9%，原始程序为 21.9%。真机部署的是学生，任务包括拔销、挂环、插销、翻箱、双手搬杆入槽和用钩拉出方块。六项真机任务中，加入教师纠正都优于仅做行为克隆。摘要未给真机逐项成功率、试验次数或误差范围。仿真数字衡量教师，真机比较衡量学生的训练方式。

## 局限

从成功执行提取中间状态，依赖脚本能产出足够多且有代表性的成功片段。值得核查脚本成功非常稀少时初始化还能否奏效，以及仿真中见过哪些扰动。真机结果支持纠错训练在所测六项任务中的一致方向，摘要无法给出收益大小。

- **判断**：值得读到中间状态采样、动作择优和学生纠错三处，这些细节决定已有脚本能提供多少训练价值。

## 研究关联

已有脚本只要偶尔能把任务推进到后期，就可能有两种复用方式。成功片段提供适合开始练习的中间状态，脚本动作则作为教师可择优采纳的候选。学生在自己走偏的地方再学一遍，解决的是训练示范与实际执行会遇到不同状态的问题。

### 下一步读哪里

先核查中间状态如何从成功脚本中抽取，教师在偏离脚本后怎样得到可比较的脚本动作。再看真机纠错对照是否控制数据量，并查物理随机化覆盖哪些扰动。

- **概念**：智能体 Agent 机器人学习 具身智能评测与基准
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/CodeScaff From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Po.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Coding agents can write programs for robotic manipulation, but these programs often rely on precise object poses and struggle to recover when a grasp slips or an object moves unexpectedly. We present CodeScaff, a framework that uses agent-written programs as temporary scaffolds for reinforcement learning. A teacher starts from intermediate states of successful program executions. It imitates a program action only when the critic predicts a higher return than for the teacher's own action. We then train a visuomotor student on teacher demonstrations and corrective actions at states the student visits. Across ten simulated tasks under physical randomization, the learned teachers achieve a mean success rate of 95.9%, compared with 21.9% for the original programs. We deploy the students on a mobile bimanual robot without further training. The robot extracts a pin, hangs a ring, inserts a peg, and flips a crate. It also carries a bar with both hands to fit it into a slot and uses a hook to pull a cube from a rack. Teacher corrections improve real-world success over behavior cloning alone on all six tasks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16912v1
- Authors: Jinhe Tang, Yuhao Wei, Ruixiao Dai, Yanan Zhou, Weiming Zhi
- Published: 2026-12-10T15:17:10Z
- Age days: 1

</details>
