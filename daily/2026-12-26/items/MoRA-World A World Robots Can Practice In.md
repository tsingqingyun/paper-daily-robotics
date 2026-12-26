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
url: "https://arxiv.org/abs/2612.40964"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 38
created: 2026-12-26
concepts: ["智能体 Agent", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# MoRA-World: A World Robots Can Practice In

> [!summary] 这篇论文到底做了什么（基于摘要）
> MoRA-World 把三维仿真和视频生成结合起来，让机器人在虚拟环境中练习。它最巧的地方是用 OMP 把一次示范变成能在多种布局下执行的任务程序，再给仿真验证过的动作配上逼真的视觉观测。

## 问题

训练机器人需要反复尝试同一个任务，还要改变物体位置、观察失败并重新开始。真机数量有限，每次重置场景都费时费力。即使只有一次真实示范，也需要想办法生成更多动作合理、画面与动作对应的训练样本。

### 用一个例子理解

理解用例（非论文实验）：输入一次把杯子放到托盘上的示范。程序提取抓杯、移动、放下的顺序，在杯子和托盘换位置后重新规划。仿真确认轨迹可执行，再生成对应的双视角视频，输出新的观测与动作训练样本。

## 创新点或方法

作者把机器人如何运动、场景看起来怎样分开处理。三维信息提供运动和空间约束，可以简单到夹爪轨迹的图像投影，也可以是完整仿真场景。视频模型根据这些约束和初始图像预测物体反应，同时生成头部与腕部视角。训练时先统一不同机器人的动作表示，用跨平台视频预训练，再适配按时间顺序生成视频并进行蒸馏。运行时，策略根据生成画面出动作，物理引擎更新场景。用于策略训练时，OMP 还负责扩展示范，产生新的动作与观测配对。

### 方法如何工作

1. 把不同平台的操作映射到共享动作空间，使视频模型能从多种机器人和人手的经验中学习。
2. 输入初始画面与三维引导，预测动作后的场景，并用三维视点记忆保留重新看向同一区域时需要的细节。
3. 让编程智能体把单次示范转成任务程序，使其能针对新布局规划动作并在失败后重试。
4. 保留仿真验证过的轨迹，配上生成的视觉观测，用这些样本训练或微调策略。

### 必要术语

- 三维引导：用空间位置和运动信息约束画面生成，帮助视频模型知道机器人正在怎样移动。
- 因果自回归生成：根据已经出现的信息逐段生成后续画面，使模拟器能够响应刚收到的动作。
- OMP：从一次示范扩展出多条轨迹，再为轨迹生成逼真观测的数据生产流程。

## 证据

据摘要，预训练数据超过 5,000 小时，覆盖七种机器人平台及人手。蒸馏后每段视频只需四步去噪，支持 24 fps 的实时 VR 遥操作。在三个桌面任务和两个移动任务上，基线策略的真机平均成功率为 18%，使用 OMP 数据训练或微调后为 66%。这说明整套数据生成流程在这些任务上有效，不能据此单独计算视频生成的贡献。

## 局限

作者说明三维引导可以有不同精细程度。我会核查引导较弱时，生成的接触、遮挡和物体运动是否仍与实际状态一致。真机策略成功率也不能直接证明模拟器能准确预测任意策略的表现。

- **判断**：值得深入读 OMP 的任务程序生成和轨迹验证过程，这是理解一次示范为何能扩展成有效训练数据的关键。

## 研究关联

只有少量示范时，值得尝试提取示范背后的任务规则。物体换位置后重新规划，可以得到真正不同的动作轨迹，让训练数据同时覆盖视觉变化和操作变化。

### 下一步读哪里

先查任务程序如何获得物体信息、怎样判定失败并重规划，再看是否有相同轨迹配不同渲染方式的对照。还要核查真机基线使用了多少数据。

- **概念**：智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/MoRA-World A World Robots Can Practice In.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.40964v1 Announce Type: new Abstract: Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and initial images, a video model built on MiniMax H3 predicts how objects in the scene respond to the robot's actions and renders synchronized head and wrist views. A shared action space for cross-embodiment control lets us pretrain MoRA-World on over 5,000 hours of manipulation video spanning seven robot platforms and human hands. A 3D viewpoint memory helps preserve scene details across revisits. We adapt the pretrained model for causal autoregressive generation and distill it to four denoising steps per video chunk, enabling live VR teleoperation at 24 fps. In closed-loop evaluation, a policy acts on the rendered views, and a physics engine updates the scene in response. For policy learning, we introduce One $\rightarrow$ Many $\rightarrow$ Photorealistic (OMP). A coding agent translates a single demonstration into a task program that plans motions for new layouts and replans after failures. OMP pairs each trajectory verified in simulation with observations rendered by MoRA-World. Across three tabletop and two mobile tasks, mean real-robot success rose from 18% for the baseline policies to 66% for policies trained or fine-tuned with OMP data. We hope this hybrid approach paves the way for robot learning at scale, turning limited real-world experience into a rich diversity of simulated interactions for policy learning and evaluation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40964
- Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
