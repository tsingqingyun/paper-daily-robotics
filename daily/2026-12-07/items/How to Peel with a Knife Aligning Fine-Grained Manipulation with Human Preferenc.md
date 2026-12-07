---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "Berkeley BAIR Blog"
url: "https://bair.berkeley.edu/blog/2026/12/02/peel/"
published: "Wed, 02 Dec 2026 01:00:00 -0800"
age_days: 4
score: 28
created: 2026-12-07
concepts: ["智能体 Agent", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference

> [!summary] 这篇论文到底做了什么（基于摘要）
> How to Peel with a Knife 先用示范教机器人稳定削皮，再用人工质量评分和可测指标训练一个动作修正策略。第二阶段只学怎么微调基础动作，让机器人有机会改善已经能完成的操作。

## 问题

削皮时，果蔬的曲面、硬度和接触力随位置变化，动作一偏就可能漏削或削得太深。完成削皮也有质量差别，厚度能测，整片皮是否平整、外观是否理想则更适合由人综合判断。高质量示范难收集，靠手写奖励也难把这些标准都表达出来。

### 用一个例子理解

理解用例（非论文实验）。机器人削一块弧面橡皮泥，输入是腕部图像、手臂运动状态和接触力。示范让基础策略学会沿表面连续刮削。人给不同回合留下的表面打分，并结合刮屑厚度训练奖励模型。修正策略据此学习在易留下深痕的一段改变基础动作，输出一条微调后的刮削轨迹。

## 创新点或方法

第一阶段用演示训练扩散策略。机器人结合腕部相机、自身运动状态和力矩传感器读数学习基本削皮动作。第二阶段请标注者给完整回合的视觉效果打等级分，再把评分与逐步果皮厚度等量化指标用于训练奖励模型。基础策略随后冻结，由残差策略在奖励模型的指导下学习动作修正。摘要描述了基础动作加修正的执行方式，未说明推理时是否还需运行奖励模型。

### 方法如何工作

1. 采集带图像、自身运动状态和力矩读数的削皮示范，使训练数据覆盖刀具与果蔬接触时的变化。
2. 用示范训练基础扩散策略，得到能执行基本削皮动作的控制策略。
3. 收集完整回合的人工等级评分，并结合厚度等量化测量，训练能给削皮质量打分的奖励模型。
4. 冻结基础策略，用学习到的奖励训练残差策略，使它能对基础动作施加细小修正。

### 必要术语

- 扩散策略：通过逐步去噪生成动作的策略；这里用它学习示范中的基础削皮动作。
- 偏好微调：用人对结果的质量判断继续训练；本文把整段评分与量化指标结合成学习信号。
- 残差策略：给现有动作预测修正量的策略；这里用它改变动作细节，同时保留冻结的基础策略。

## 证据

摘要报告，真机在黄瓜、苹果和土豆等果蔬上每种使用 50–200 条示范，平均成功率超过 90%。相对仅用基础策略，偏好微调带来最高 40% 的表现增幅，摘要未交代增幅对应的指标及其统计口径。摘要还报告了同类未见实例和起始姿态上的迁移，以及苹果训练策略在土豆或黄瓜上的跨类别测试，称跨类别测试成功率保持在 90% 以上。给出的数字支持这些果蔬上的执行与迁移，质量改善的幅度还需看分项指标。

## 局限

作者指出，收集人工偏好仍是负担，整段评分在长任务里也难以归到某个具体动作。我的待核查问题是，微调收益分别来自人工评分、客观厚度指标还是额外训练，以及成功率能反映多少视觉质量。真机跨类别结果覆盖摘要所述的果蔬与装置，换工具或装置后的表现仍待核查。

- **判断**：值得读到奖励模型和基础策略对照，尤其要看整段外观评分如何变成具体动作的修正依据。

## 研究关联

当动作已经有较可靠的基本形态，而成品好坏可以让人比较时，可以单独学习小幅修正。这样可以把示范用在最难从评分里学出的接触动作上，把人工评分用在示范难以统一表达的质量标准上。

### 下一步读哪里

先找成功和质量的操作定义，查明最高 40% 改善对应哪个指标及基线。再看整段人工评分与逐步厚度如何合并、残差修改哪种动作量，以及跨类别测试中训练与测试果蔬怎样划分。

- **概念**：智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/How to Peel with a Knife Aligning Fine-Grained Manipulation with Human Preferenc.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Many essential robotic manipulation tasks – ranging from food preparation to surgery and craftsmanship – remain stubbornly out of reach for autonomous systems. What makes these tasks so difficult? Unlike standard operations (e.g. pick-and-place) where success is binary, tasks like peeling a potato are characterized by contact-rich, force-sensitive dynamics and defined by implicit success criteria. In these domains, the notion of “success” is continuous and highly subjective (e.g. smoothness of motion, aesthetics of peel). The difficulty of collecting high-quality demonstration data and explicitly engineering a reward function for these fine-grained tasks thus presents a massive challenge for robot learning. In our recent paper – “How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference” – we tackle this challenge using peeling with a real kitchen knife as a representative example. We introduce a two-stage learning framework that combines force-aware imitation learning with preference-based finetuning, enabling a robot to peel various produce with over 90% success rates and remarkable zero-shot generalization capabilities. A Simple Idea: Learn Physics First, Then Learn Taste Our key idea is straightforward: first learn how to do the task, then learn what good looks like. We implement this as a two-stage learning framework that cleanly decomposes the problem: learn complex contact dynamics from demonstrations, and subjective task quality from human preferences. Stage 1: Learn the Physics (Imitation Learning) For this task, we use a 7-DoF Kinova Gen3 arm equipped with impedance control to safely handle the complex contact dynamics. A custom-designed mount holds a standard kitchen knife at the end-effector. To provide the policy with rich contextual information, we attach a 6-axis force-torque sensor to the wrist, as well as two wrist cameras pointing directly towards the knife and the produce. First, we want the robot to acquire a robust, general baseline behavior. We collect a small number (50~200) of human demonstrations of peeling using the robot arm. By integrating visual, proprioceptive, and force-torque sensor streams, we train a base diffusion policy via imitation learning. Using a relative end-effector trajectory for proprioception and featuring the raw visual inputs enable the base policy to better generalize across produce variations. This initial imitation learning phase allows the robot to learn the fundamental motions and force modulation required to safely interact with the produce and reliably execute the peeling motion. Stage 2: Learn What “Good” Means (Preference-Based Finetuning) While the base policy learns to peel, it doesn’t necessarily understand the quality of the peel. Specific parameters like peel thickness can be measured objectively, but factors like peel smoothness or visually appealing results require holistic human judgment. To bridge the gap between raw sensor data and perceived task excellence, we ask human annotators to evaluate complete peeling episodes on a Likert-type scale based on overall visual fidelity. We use this qualitative human feedback, combined with quantitative task metrics (e.g. peel thickness per step), to train a reward model. Peeling quality varies across complete episodes: cuts can miss the peel or produce strips of different lengths and thicknesses. Human ratings help the reward model capture these differences. Finally, we freeze our base diffusion policy and learn a residual policy that predicts fine action corrections guided by the learned reward model. This effectively aligns the robot’s behavior with human notions of task quality. Results: Capable and Generalizable Peeling Policies With only 50~200 demonstrations per produce, our system achieves over 90% average success rates across challenging items including cucumbers, apples, and potatoes. Crucially, the preference-based finetuning stage improves performance by up to 40% over the base policy alone. Our policies also generalize zero-shot in two distinct ways: 1. Robustness to In-Category Variations Produce is inherently diverse. For produce types seen during training (e.g. apples), our policy successfully generalizes to novel start poses and diverse instances with varying sizes, geometries, compliance levels, and surface textures. The policy dynamically adapts its forces and motions to maintain a consistent peel. 2. Zero-Shot Cross-Category Generalization What happens if we take a policy trained only on apples and test it on a potato or a cucumber? Without any further training or supervision, we subjected our system to substantial domain shifts in geometry and mechanical properties. Surprisingly, the learned policies exhibit remarkable transferability. They maintain stable contact, adaptive force modulation, and consistent task execution across entirely novel produce classes, maintaining over 90% success rates. Looking Forward: The Shift from Task Completion to Task Quality Our empirical findings point to a broader pattern for learning fine-grained manipulation: imitation learning → reward modeling → preference-based finetuning (alignment). This decomposition bears a striking conceptual resemblance to recent trends in large language models, where pretraining is followed by instruction tuning and reinforcement learning from human feedback (RLHF). For robots to operate effectively in human environments, we must move beyond the binary question of whether a task has been completed, toward a nuanced evaluation of how the task is performed. However, in physical domains, reward functions are severely bottlenecked by complex contact dynamics, partial observability, and the high cost of errors (which can irreversibly damage objects or the environment). By allowing humans to directly express comparative judgments over outcomes, the role of the human shifts from that of a reward designer to that of an evaluator. This is a vastly more intuitive and scalable interaction paradigm for tasks where quality is difficult to formalize but easy to recognize. Despite these promising results, several exciting challenges remain open for the community: Data Efficiency: Our approach relies on a nontrivial amount of human preference data. How can we reduce the human-in-the-loop bottleneck? Passive Preference Learning: Can preferences be learned without explicit human annotation, for example passively from large-scale, unstructured video data? Long-Horizon Credit Assignment: Scaling this framework to highly compositional tasks introduces complexity in assigning credit across extended, multi-step sequences of actions. Autonomous Exploration: Integrating preference-based alignment with autonomous exploration will be critical for enabling continual, unsupervised improvement in real-world settings. The central insight, however, is clear: progress in robotics will increasingly depend not just on learning effective control policies, but on aligning those policies with human intent. The future of robot learning lies not merely in learning to act, but in learning to act well. Citation @article { lin2026how , author = {Lin, Toru and Deng, Shuying and Yin, Zhao-Heng and Abbeel, Pieter and Malik, Jitendra} , title = {How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference} , journal = {arXiv:2603.03280} , year = {2026} }

### 来源

- Source: Berkeley BAIR Blog
- URL: https://bair.berkeley.edu/blog/2026/12/02/peel/

- Published: Wed, 02 Dec 2026 01:00:00 -0800
- Age days: 4

</details>
