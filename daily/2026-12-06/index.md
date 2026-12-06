---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: mixed
created: 2026-12-06
---

# 2026-12-06 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先追一个问题：机器人换了观测条件、接触负载或执行硬件后，原来有效的动作为什么失效？先读 ADC，看怎样从学生策略的失败倒查示范数据；读 Thor2，看保持力与动作的时间对应为何比仅保留力的分布更有效；读 CrossWAM，看换相机后怎样用执行反馈修正一段动作。两份 BAIR 会议日程可用来找论文。
> **趋势**：前五篇的共同线索：三篇技术论文都在检查策略真正能用到什么信息。ADC 用学生的失败反查示范，Thor2 从可用观测历史推断负载，CrossWAM 把预测视频留到执行时，用实际画面校正后续动作。

- **规模**：2545 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 22、多模态基础模型 22、视觉语言动作模型 VLA 21、世界模型 14、机器人学习 12、智能体 Agent 11、Sim2Real 1
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [BAIR at CoRL 2026](items/BAIR%20at%20CoRL%202026.md)

> 《BAIR at CoRL 2026》是伯克利相关研究在机器人学习会议上的日程索引。它可以帮你查到一项工作的报告、海报或专题研讨会场次。

- **能借鉴什么**：可以用标题把一个宽问题缩小成可查的问题。例如，若关心机器人能否把学过的动作重组成新任务，先定位《Diagnosing Compositional Generalization in Sequential Robot Tasks》，读原文时直接问：训练中已见过哪些子任务，测试又留出了哪些新组合？
- **值得读吗**：扫标题和场次即可，找到目标后再用论文原文判断机制和证据。

<details><summary>实验依据</summary>

输入日程列出 33 篇主会论文和 4 项最新研究结果海报，并注明主会演示赛道未纳入。数字描述页面覆盖范围。条目里的报告类型、场次和海报编号可以用来定位展示，但现有材料没有提供论文的测试条件、基线、指标或结果。

</details>

### 2. [BAIR at NeurIPS 2026](items/BAIR%20at%20NeurIPS%202026.md)

> 《BAIR at NeurIPS 2026》把带有伯克利署名的论文和相关活动汇成三地议程。它最适合用来按研究问题挑原文，并查到对应会场。

- **能借鉴什么**：从议程筛选论文时，可以先想清楚自己缺哪种证据。想弄清多模态智能体在哪类交互中失败，可以从 VisGym 查环境和任务怎么构造，再用《Acting Without Knowing》追问测试是否单独测了动作后果理解。
- **值得读吗**：把这页读到能定位原文即可，赛道和会场信息适合缩小阅读范围，结果仍须逐篇核查。

<details><summary>实验依据</summary>

输入日程统计了 224 篇论文，其中主赛道 168 篇、评测与数据集赛道 51 篇、立场赛道 5 篇，另列口头报告和短讲标签。这些是日程的收录统计。标题可以说明研究方向，现有材料无法回答某个基准测了哪些模型、怎样评分或得到了多大差距。

</details>

### 3. [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](items/Agentic%20Data%20Curation%20Coding%20Agents%20Can%20Train%20Policies%20to%20Privileged-Code%20Succes.md)

> Agentic Data Curation（ADC）让编程智能体根据学生策略的失败，回头改生成示范的教师程序。每轮用新示范重训，再跑任务看学生是否真的学会。

- **能借鉴什么**：挑示范时可以直接检查一件事：学生在出错前看到的线索，足不足以决定下一步？如果能改数据生成器，就能统一有歧义的动作，或者专门生成从轻微偏差中恢复的轨迹，再用学生的执行结果验收。
- **值得读吗**：值得读到 Coffee 的逐轮干预和最终配方，可以看到一次失败怎样变成可验证的数据修改。

<details><summary>实验依据</summary>

在四个 MimicGen 仿真任务上，教师成功率至少 97%，同样训练流程下得到的 ACT 学生只有 10–69%；每套训练数据包含 1,000 条示范，测试用 200 个留出场景 [S13](https://arxiv.org/html/2612.06252v1#S2.F2) [S14](https://arxiv.org/html/2612.06252v1#S2.SS2.p1.1)。正文报告，相对基准数据及其配方，11 个单任务的平均成功率从 34.5% 升至 98.0%，两套多任务 VLA 的 15 项任务从 63.5% 升至 94.7% [S11](https://arxiv.org/html/2612.06252v1#S1.I1.i3)。真机零样本插盘和放胶带分别成功 20/20、19/20，训练用的是各自的仿真数字孪生 [S24](https://arxiv.org/html/2612.06252v1#S4.SS2.SSS0.Px3.p1.1) [S25](https://arxiv.org/html/2612.06252v1#S4.T4) [S26](https://arxiv.org/html/2612.06252v1#S4.T4.4.1)。

</details>

### 4. [Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors](items/Thor2%20Force-Aware%20Humanoid%20Whole-Body%20Control%20from%20Aligned%20Motion-Force%20Priors.md)

> Thor2 让人形机器人在手上受力时还能跟上参考动作、稳住全身。它用同步录制的人体动作和双手受力教机器人何时该补偿，部署时从观测历史估计负载相关状态。

- **能借鉴什么**：如果数据里的外力与任务阶段紧密相关，可以先做一个简单的对照：保留同一批力，只打乱它们与动作的配对。这样能看出模型需要学的是抵抗多大扰动，还是在特定姿势和时机做补偿。
- **值得读吗**：值得细读错配力与去掉残差支路的两组消融，它们分别检验了同步数据和控制器改动的作用。

<details><summary>实验依据</summary>

Unitree G1 混合负载仿真中，Thor2 的跟踪成功率为 85.33%，最强基线 HEFT 为 78.14%；此指标同时要求不跌倒且跟踪误差不过度持续 [S20](https://arxiv.org/html/2612.05666v1#S3.T2.5.1)[S22](https://arxiv.org/html/2612.05666v1#S4.p2.1)[S28](https://arxiv.org/html/2612.05666v1#S4.SS3.p1.1)。在另一组回放实录力的仿真消融里，完整模型为 89.82%，保留力分布但打乱动作与力的配对后为 82.34% [S16](https://arxiv.org/html/2612.05666v1#S3.T1.5.1)[S24](https://arxiv.org/html/2612.05666v1#S4.SS1.p1.1) [S25](https://arxiv.org/html/2612.05666v1#S4.SS1.p2.1)。真机零样本展示包括 VR 遥操作拉车、提水袋和开门 [S4](https://arxiv.org/html/2612.05666v1#S1.F1)[S6](https://arxiv.org/html/2612.05666v1#S1.p3.1)；VLA 自主推拉车最高提升 50 个百分点的结果来自仿真，所给节选未列逐条件基线分数 [S1](https://arxiv.org/html/2612.05666v1#abstract1.1)。

</details>

### 5. [CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation](items/CrossWAM%20Imagine%2C%20Execute%2C%20Refine%20for%20Zero-Shot%20Cross-Embodiment%20Manipulation.md)

> CrossWAM 让机械臂在没有目标机器人示范的情况下，换机械臂、换相机也能尝试同一任务。它预测去掉源机械臂外观的未来画面，执行一部分动作后，用新画面修正这一段里还没执行的动作。

- **能借鉴什么**：如果要用预测来修正动作，先检查预测与实拍之间最大的差异是不是你真想纠正的事。论文的 ARX 仿真消融里，只加校正器会掉分；先改未来画面的表示，再加校正器才在换视角时明显获益 [S27–S29]。
- **值得读吗**：值得读到校正器的训练样本和组件消融，弄清为何换了外观以后，直接比较两幅画面反而可能误导控制。

<details><summary>实验依据</summary>

RoboTwin 2.0 双臂仿真以默认相机下的 Aloha-AgileX 为源。换到未见 ARX 并降低相机，CrossWAM 成功率 56.7%，该列最强对照 34.6%；换到未见 Franka 并降低相机，成功率 28.5%，对照最高 13.7% [S20](https://arxiv.org/html/2612.05268v1#S4.T1) [S21](https://arxiv.org/html/2612.05268v1#S4.T1.10)。真机用 ARX 和未见的 Piper，跨四种条件相对预训练 Fast-WAM，抓放平均成功率从 67.5% 到 85.0%，擦白板从 30.0% 到 45.0% [S24](https://arxiv.org/html/2612.05268v1#S4.T2.8) [S25](https://arxiv.org/html/2612.05268v1#S4.F4)。首个预测视频延迟从 559 ms 到 288 ms，这项指标计到视频首次输出 [S27](https://arxiv.org/html/2612.05268v1#S4.T3.1) [S28](https://arxiv.org/html/2612.05268v1#S4.T3) [S29](https://arxiv.org/html/2612.05268v1#S4.SS4.SSS0.Px1.p1.1)。

</details>

## 扫读 7 篇

- [Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models](items/Think%20Less%2C%20Act%20Better%20Adaptive%20Reasoning%20for%20Vision-Language-Action%20Models.md) — AWARE 让机器人按当前控制状态决定该不该推理、推理什么、写多少。它用原策略自己的动作预测筛出仍能预测动作的短推理，再把这种写法学进策略。
- [SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning](items/SageVLA-A2%20Zero-Shot%20Instruction%20Following%20with%20Unified%20Autoregressive%20Reasoning.md) — SageVLA-A2 让机器人结合过去几帧判断任务做到哪一步，再生成下一步动作。它把画面、推理文本和离散动作放进同一个序列模型里学习，并用轻量解码器输出连续控制。
- [DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks](items/DemoPrior%20Learning%20a%20One-Shot%20Demo-to-Action%20Policy%20for%20Unseen%20Robot%20Tasks.md) — 给 DemoPrior 一段新任务的示范视频，它先把示范里的对象关系和运动方式变成当前场景中的初步动作。机器人边看边修正这些动作，执行新任务时无需为该任务更新策略。
- [Next-WAM: Any-to-any World Action Model for Robotic Manipulation](items/Next-WAM%20Any-to-any%20World%20Action%20Model%20for%20Robotic%20Manipulation.md) — Next-WAM 让同一个模型读懂子任务、学习预测未来画面，并输出一段连续动作。训练时用未来图像预测提供监督，执行时用注意力遮罩让动作输出无需等待未来图像生成。
- [StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation](items/StriPE%20A%20Phase-Aware%20Two-Stage%20Training%20Framework%20for%20Effective%20and%20Efficient%20Ro.md) — StriPE 在机械臂空中移动时用较稀的动作步，在接触物体时保留较密的动作。强化学习阶段也用同一套阶段划分，把固定的探索预算更多用在接触关键的步骤上。
- [JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models](items/JPT-Pruner%20Joint%20Patch-Token%20Pruning%20for%20Vision-Language-Action%20Models.md) — JPT-Pruner 用上一帧的注意力预测当前帧哪里值得算，分别在视觉编码前删图像块、在语言模型前删视觉 token。它可以直接用在已有 VLA 上，无需重新训练。
- [Agentic Policies: A Tutorial](items/Agentic%20Policies%20A%20Tutorial.md) — 《Agentic Policies》教你把一个现成语言或视觉语言模型接进机器人控制循环。模型每轮决定要看什么或怎么动，接收结果后再决定，无需在该机器人或任务上训练模型。

## 其余存档 12 篇

- [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](items/S%24%202%24Mem%20From%20Sparse%20Cues%20to%20Decision-Relevant%20Memory%20in%20Vision-Language-Action.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [Fast-RUA: Post-Training a Real-Time Robot-Use Agent](items/Fast-RUA%20Post-Training%20a%20Real-Time%20Robot-Use%20Agent.md) · 多模态基础模型 智能体 Agent 机器人学习 具身智能评测与基准
- [Learning Task Completion: Unified Training for VLA and Egocentric Video](items/Learning%20Task%20Completion%20Unified%20Training%20for%20VLA%20and%20Egocentric%20Video.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [What Transfers to Action: Linking VLM Capabilities to VLA Performance](items/What%20Transfers%20to%20Action%20Linking%20VLM%20Capabilities%20to%20VLA%20Performance.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT](items/When%20Does%20a%20Small%20VLA%20Pay%20Off%20A%20Controlled%20Study%20of%20SmolVLA%20and%20Diffusion%20Policy.md) · 多模态基础模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning](items/CARE-VLA%20Context-Aware%20Retrieval%20of%20Execution%20Experience%20for%20Agentic%20VLA%20Plannin.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准
- [Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models](items/Aligning%20Imagination%20to%20Action%20Self-Imagination%20Post-Training%20for%20World%20Action%20M.md) · 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision](items/PEACH%20Grasping%20Fast%2C%20Accelerating%20Objects%20with%20a%20VLA%20and%20High-Speed%20Vision.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts](items/LoopEngine%20Recursive%20Self-Improvement%20of%20Generalist%20Robot%20Policies%20from%20Deployme.md) · 世界模型 具身智能评测与基准
- [Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures](items/Beyond%20Motion%20Execution%20Benchmarking%20Embodied%20Agents%20on%20Wet-Lab%20Operations%20and%20P.md) · 多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control](items/What%20Should%20an%20Embodied%20Policy%20Model%20Remember%20Learning%20Policy-Sufficient%20Memory.md) · 多模态基础模型 机器人学习 具身智能评测与基准
- [Fantastic ML Discoveries and Where to Find Them](items/Fantastic%20ML%20Discoveries%20and%20Where%20to%20Find%20Them.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：2545
- 入选条目：24
- 回填已见条目：0
- 最高分论文：BAIR at CoRL 2026
- 最高分论文发布时间：Mon, 09 Nov 2026 01:00:00 -0800
- 主要技术对象分类：具身智能评测与基准 22、多模态基础模型 22、视觉语言动作模型 VLA 21、世界模型 14、机器人学习 12、智能体 Agent 11、Sim2Real 1
- 信息源错误：1
- 自动恢复信息源：0

### 信息源错误

- Google DeepMind Blog: not well-formed (invalid token): line 1, column 0 (after 3 attempts)

</details>
