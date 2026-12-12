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
url: "https://arxiv.org/abs/2612.16268v1"
published: "2026-12-10T07:33:40Z"
age_days: 1
score: 35
created: 2026-12-12
concepts: ["智能体 Agent"]
---

# Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments

> [!summary] 这篇论文到底做了什么（基于摘要）
> INOVG 让机器人按开放词汇找物体时，先借助与目标用途相关的地标决定去哪里搜。遇到挡路物体时，它会选择性地与物体交互，尝试让目标重新可达。

## 问题

机器人在陌生环境里按名字找物体，要解决两件事：推断目标大概在哪里，以及实际走过去。目标名称越具体，按房间类别猜位置就越容易失准。即使已经判断对了搜索方向，杂物堵住去路时，常规导航也可能给不出能走通的路径。

### 用一个例子理解

理解用例（非论文实验）：输入是“找到洗洁精”和机器人当前看到的室内场景。系统把水槽当作值得优先查看的功能地标，规划过去的路线。窄通道被一个可移动空盒挡住时，机器人选择移开它，再继续搜索，最终输出一条到达目标附近的可行路线和相应的执行动作。

## 创新点或方法

INOVG 把开放词汇目标映射到功能地标，用目标和地标之间的用途关联指导全局探索。沿途遇到阻挡时，系统选择路径上的物体进行交互，尝试恢复可达性。前一步给出值得搜索的位置，后一步让机器人在现有路径走不通时还能改变环境。摘要描述的是部署时的探索与交互流程，未说明这些关联和交互判断怎样训练或构建，也未交代交互候选如何排序。

### 方法如何工作

1. 把输入的目标名称关联到可能有用的功能地标，给陌生环境中的全局搜索提供方向。
2. 沿搜索方向规划到达路线，发现局部堵塞时判断原路径是否仍能走通。
3. 选择与路径上的相关物体交互，尝试解除影响通行的阻挡。摘要只说明到此。
4. 在可达性恢复后继续导航，直到到达目标物体附近。

### 必要术语

- 开放词汇 ObjectNav：按照自然语言指定的物体名称寻找并接近目标；本文关注陌生、杂乱环境中的这项任务。
- 功能地标：和目标用途有关、可以引导搜索的位置或物体；本文用它补足房间级线索。
- 路径可达性：机器人能否沿可执行路线到达目标；本文尝试通过选择性交互恢复它。

## 证据

摘要称，INOVG 在 RoboTHOR 和 HM3D-OVON 的常规导航实验中改善了开放词汇 ObjectNav，在目标入口被堵的杂乱场景里能够恢复路径可达性。作者还在移动操作真机上展示了带选择性交互的目标导航，并提到传感和建图噪声。摘要未给出具体对照方法、指标数值、堵塞场景的数量和真机试验次数，因而能确认的是作者报告的改善方向和真机可行性展示。

## 局限

作者指出细粒度目标缺乏可靠的房间级先验，并在真机演示中提到感知和建图噪声。还需核查地标猜错时如何改变探索方向，以及障碍物无法移动时如何继续规划。摘要中的真机演示支持可行性，跨场景成功率仍需看试验统计。

- **判断**：值得读到功能地标如何参与探索，以及遇到堵塞时交互是怎样被触发和选择的。

## 研究关联

找物体和走到物体前可以各用一种判断。目标太细、房间先验太粗时，可借助有用途关联的地标缩小搜索范围。确认方向后，如果问题是局部堵塞，就可以判断一次环境交互能否打开到目标的路。后者依赖机器人具备相应的操作能力。

### 下一步读哪里

先查目标到功能地标的映射怎样生成，以及地标没找到或没搜到目标时如何更新探索。再看拥堵实验里障碍怎么布置、交互成本怎么计量，以及真机实验是否覆盖不同障碍与目标。

- **概念**：智能体 Agent
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environment.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Object-goal navigation (ObjectNav) is a fundamental problem in embodied intelligence, requiring an agent to localize and reach a target object in an unknown environment. While existing ObjectNav methods show great promise in well-defined simulators, real-world environments with open-set objects and cluttered layouts, pose significant challenges in exploration for open-vocabulary goals and path reachability. To address these challenges, we propose a novel Interactive Navigation approach for Open-Vocabulary object Goals (INOVG) in cluttered environments. By mapping open-vocabulary goals to functional landmarks, INOVG presents an effective global exploration policy that alleviates the lack of reliable room-level priors for fine-grained objects. To handle obstructions in cluttered environments, INOVG selectively interacts with objects along the path to restore reachability. Experiments on RoboTHOR and HM3D-OVON demonstrate that INOVG improves open-vocabulary ObjectNav performance in standard navigation settings. Furthermore, experiments in cluttered scenarios with blocked access to the goal show that INOVG can effectively restore path reachability, underscoring the importance of context-aware interaction reasoning in cluttered environments. In addition, we deploy INOVG on a real mobile manipulation platform, and the robot successfully performs goal-driven navigation with selective object interactions, even in the presence of real-world sensing and mapping noise.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16268v1
- Authors: Siyuan Li, Qinqin Xiao, Jia Yu, Taiyan Lang, Peng Liu
- Published: 2026-12-10T07:33:40Z
- Age days: 1

</details>
