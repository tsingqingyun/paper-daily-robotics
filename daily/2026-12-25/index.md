---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
created: 2026-12-25
---

# 2026-12-25 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先解决一个问题：机器人如何从大规模数据和模拟经验中学到真正能在现实中使用的能力？首读 Scaling RL，看世界模型里练出来的策略能否迁移到未见过的真机任务。接着读 DexWLA，看人类视频预训练对灵巧手究竟有多大帮助，以及慢速推理如何配合快速控制。第三篇推荐 SKIM，它给出了一个更容易迁移的思路，研究长任务时可以先检查机器人每一步究竟需要记住什么。
> **趋势**：前五篇的共同线索：这批论文共同关注机器人训练和执行过程中信息该怎么用。Scaling RL 和 DexWLA 研究如何把更多经验转化为动作能力，SKIM 和 dVLA 则关注推理时哪些计算可以省下来。WorldOlympiad 补上了另一道检查，生成的视频即使看起来合理，也需要单独验证其物理、几何和交互表现。

- **规模**：3082 个候选 → 24 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 18、多模态基础模型 18、智能体 Agent 16、世界模型 13、视觉语言动作模型 VLA 12、机器人学习 8、Sim2Real 3
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](items/Scaling%20Reinforcement%20Learning%20in%20World%20Models%20for%20Generalist%20Embodied%20Agents.md)

> 机器人能不能先在自己预测的世界里大量练习，再去现实中完成没练过的任务？Scaling RL 用 Omni 模拟机器人行动后的画面，让 VLA 在里面反复试错，再用真机检验学到的能力。

- **能借鉴什么**：这里值得借鉴的是把任务多样性也当作训练规模的一部分。拥有世界模型后，除了增加每个任务的试错次数，还可以从真实场景出发系统地扩展练习内容，并用独立真机任务判断扩展是否有效。
- **值得读吗**：值得深读任务构造、扩规模对照和真机评测，尤其适合想弄清世界模型何时能成为有效训练环境的读者。

<details><summary>实验依据</summary>

据摘要，训练规模依次扩大到 16、64、256 和 1,024 个任务，初始场景达到 16,384 个。在 228 个未见过的真机任务上，成功率从强化学习前的 41.58% 升至 70.70%，各档扩规模均有改善。作者还报告指令遵循和执行速度改善，但未给出对应数值。这支持整套训练方案能迁移到该真机测试集。

</details>

### 2. [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](items/DexWLA%20Scaling%20Embodied%20Foundation%20Models%20for%20Agentic%20Dexterous%20Manipulation.md)

> DexWLA 让通用视觉语言模型负责理解人想做什么，让专门训练的灵巧手模型负责根据现场变化快速调整动作。论文还发现，扩大人类第一视角视频预训练，对灵巧手的帮助比对平行夹爪更大。

- **能借鉴什么**：如果操作失败经常发生在接触后的短时间内，值得分别测量高层理解指令的速度、底层修正动作的频率和受干扰后的恢复能力。这样才能判断应该改进哪一层。
- **值得读吗**：值得精读预训练规模对照和受干扰测试，这两部分分别回答了数据怎么用、分层系统遇到意外能否继续工作。

<details><summary>实验依据</summary>

据摘要，第一视角视频预训练扩大到 3.2 万小时后，在下游监督匹配时，灵巧手的成功率增益是平行夹爪的 2.4 倍。作者报告在 MoMaInf Kitchen10、Bench2Dex、DexJoCo 和 RoboCasa-GR1 仿真评测中取得最优结果。真机 Sharpa North 上，DexWLA 以 25 Hz 运行，10 项任务零样本成功率为 65%，微调后在 6 项接触密集任务上最多领先最强基线 35%。系统响应用户打断平均耗时 146.6 毫秒。受外部干扰的拼图测试中，完成率为 92.1%，Code as Policy 为 55.6%。

</details>

### 3. [dVLA: Diffusion Vision-Language-Action Model with Multimodal Chain-of-Thought](items/dVLA%20Diffusion%20Vision-Language-Action%20Model%20with%20Multimodal%20Chain-of-Thought.md)

> dVLA 尝试让机器人在同一个扩散学习过程中同时学会看场景、理解指令和生成动作。它还通过复用推理中的已有计算，缓解扩散模型反复计算带来的延迟。

- **能借鉴什么**：一个可以借鉴的研究问题是，给动作模型增加中间的视觉和语言推理监督，是否能减少选错物体、误解关系等错误。验证时可以把目标识别正确率和最终操作成功率分开统计，观察改善发生在哪一步。
- **值得读吗**：值得深入看统一扩散目标和消融实验，摘要足以说明系统表现，但还不足以复述它最有新意的推理机制。

<details><summary>实验依据</summary>

据摘要，dVLA 在 LIBERO 仿真基准上的平均成功率为 96.4%，超过参与比较的离散和连续动作策略，作者称达到当时最优。两种推理优化在测试时最多带来约 2 倍加速。真实 Franka 机器人也完成了多类任务，包括需要多步规划的料箱抓取，但摘要没有提供真机成功率、试验次数、基线成绩或绝对推理耗时。

</details>

### 4. [Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation](items/Selection%2C%20Not%20Compression%20Adaptive%20Context%20Management%20for%20Embodied%20Agents%20in%20Lo.md)

> SKIM 让机器人每一步只翻看当前任务最需要的几条历史记录。它分别挑选画面、计划、动作反馈和经验，还能学会什么时候应该多看一些、什么时候可以少看。

- **能借鉴什么**：当任务目标明确、历史记录很多时，可以先把不同来源的信息分开筛选。例如几乎重复的画面可以少留，而一次关键的抓取失败值得保留。这个设计尤其适合底层模型无法重新训练、只能改变输入的系统。
- **值得读吗**：推荐优先读算法和消融部分，尤其值得弄清无需训练的筛选规则已经能解决多少问题，再判断是否值得增加强化学习。

<details><summary>实验依据</summary>

据摘要，在长程仿真任务中，SKIM 使输入 token 减少 53.0%，延迟降低 24.4%，平均成功率提高 8.3 个百分点。真机平均成功率从 58.3% 升至 71.7%，同时输入 token 减少 73.0%，延迟降低 55.0%。这些结果支持在所测任务上缩短输入可以兼顾效率和成功率。摘要没有给出具体任务集、比较基线名称和各组件的独立结果。

</details>

### 5. [WorldOlympiad: Can Your World Model Survive a Triathlon?](items/WorldOlympiad%20Can%20Your%20World%20Model%20Survive%20a%20Triathlon.md)

> WorldOlympiad 把视频世界模型分成三项来考，分别检查物理规律是否合理、换个视角后空间结构是否一致，以及连续下达动作指令时场景能否正确延续。这样能看清一个画面逼真的模型究竟在哪种能力上出错。

- **能借鉴什么**：如果要用生成视频支持动作规划，可以根据用途选择验收项目。涉及推动和碰撞时先查物理规律，需要移动视角寻找物体时重点查几何一致性，需要连续执行操作时再查跨片段状态是否保留。这样的结果更容易指导后续改进。
- **值得读吗**：值得细读指标定义和评测可靠性验证，尤其适合准备挑选世界模型的人，摘要中的定性结果还不足以支持模型选型。

<details><summary>实验依据</summary>

据摘要，评测覆盖游戏、机器人和一般现实场景视频，作者在多个先进模型上观察到物理推理、三维一致性及长程交互方面的不足。摘要列出了各项检查内容，但没有给出模型名单、数据规模、具体指标公式、各模型得分或与人工判断的一致率。因此可以了解评测能诊断哪些问题，暂时无法据此判断哪类模型最好、哪项短板最严重。

</details>

## 扫读 7 篇

- [StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models](items/StateVLA%20Persistent%203D%20State%20Learning%20for%20Geometry-Grounded%20Vision-Language-Acti.md) — StateVLA 让机器人从看懂指令到决定机械臂怎么动，始终能使用物体的真实三维位置和方向。它把任务含义与空间几何分开表示，再从整个工作空间逐步缩小到抓取点附近，算出末端姿态。
- [PF-RL: Progress Field Reinforcement Learning via Goal-Conditioned Value Geometry for Vision-Language-Action Models](items/PF-RL%20Progress%20Field%20Reinforcement%20Learning%20via%20Goal-Conditioned%20Value%20Geometry.md) — PF-RL 通过学习当前状态离任务目标有多远，判断机器人刚才那一步有没有推进任务。它把这种距离对应的价值变化变成训练反馈，让长任务中的中间动作也能获得评价。
- [Litchi: A Multiscale Agentic Simulator for Physical AI](items/Litchi%20A%20Multiscale%20Agentic%20Simulator%20for%20Physical%20AI.md) — Litchi 让编程智能体参与搭建仿真世界、编写物理求解组件和开发机器人策略，由人提供实测信息并核验结果。它根据机器人需要分辨多小的空间变化、多久做一次决策，选择不同精度的仿真环境。
- [Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation](items/Predicting%20What%20Matters%20Calibrated%20Action%20Risk%20for%20Accepting%20Latent%20Forecasts%20in.md) — Action-Risk Halting 帮机器人决定可以放心使用多远的未来预测。它专门估计预测误差会不会让机械臂做出明显不同的动作，一旦风险过高就停止向前预测。
- [VLA-JEPA: Enhancing Vision-Language-Action Model with Latent World Model](items/VLA-JEPA%20Enhancing%20Vision-Language-Action%20Model%20with%20Latent%20World%20Model.md) — VLA-JEPA 用视频训练机器人理解接下来可能发生什么。它让模型只看当前画面，预测未来画面的内部表示，再用机器人动作数据训练动作输出模块。
- [RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](items/RUA-Arena%20Benchmarking%20Recursive%20Self-Improvement%20for%20Robot-Use%20Agents.md) — RUA-Arena 想测清楚，机器人经过反复练习学到的东西，换个环境还能不能用。它让不同的智能体软件系统分别练习，随后冻结改进成果，再到陌生条件下考试。
- [OmniSAT: Compact Action Token, Faster Auto Regression](items/OmniSAT%20Compact%20Action%20Token%2C%20Faster%20Auto%20Regression.md) — OmniSAT 把一段机器人动作压缩成少量离散符号，让自回归模型少预测很多步。它先用曲线表示连续轨迹，再把位移、旋转和夹爪动作分别从粗到细地编码。

## 其余存档 12 篇

- [LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence](items/LLaVA-OneVision-2.5%20Towards%20Codec-Native%20Full-Frame-Rate%20Streaming%20Intelligence.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [Agent-Guided Reinforcement Learning for Robot Policy Improvement](items/Agent-Guided%20Reinforcement%20Learning%20for%20Robot%20Policy%20Improvement.md) · 多模态基础模型 智能体 Agent 机器人学习
- [Zeva: In-Context Causal Learning for Generalizable Embodied Manipulation](items/Zeva%20In-Context%20Causal%20Learning%20for%20Generalizable%20Embodied%20Manipulation.md) · 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [F4R: Failure-Driven Recognition, Reconstruction, Refinement, and Redeployment for Continual Robot Self-Improvement](items/F4R%20Failure-Driven%20Recognition%2C%20Reconstruction%2C%20Refinement%2C%20and%20Redeployment%20for.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 Sim2Real 具身智能评测与基准
- [Improving Generalist Policies via Contrastive Flow at Test-Time](items/Improving%20Generalist%20Policies%20via%20Contrastive%20Flow%20at%20Test-Time.md) · 多模态基础模型 世界模型 视觉语言动作模型 VLA 具身智能评测与基准
- [Mira-Action: Canonical Visual Action Maps for Robotic World Models](items/Mira-Action%20Canonical%20Visual%20Action%20Maps%20for%20Robotic%20World%20Models.md) · 世界模型 具身智能评测与基准
- [Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies](items/Knowing%20When%20to%20Stop%20Risk-Controlled%20Internal%20Stopping%20for%20Vision-Language-Actio.md) · 多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- [AirGroundBench: How Well Do Multimodal Large Language Models Perceive, Align, Reason, and Act in Air-Ground Embodied Environments?](items/AirGroundBench%20How%20Well%20Do%20Multimodal%20Large%20Language%20Models%20Perceive%2C%20Align%2C%20Rea.md) · 多模态基础模型 智能体 Agent 具身智能评测与基准
- [LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](items/LocoMan%20A%20Large-Scale%20Dataset%20and%20Benchmark%20for%20Whole-Body%20Humanoid%20Loco-Manipul.md) · 智能体 Agent 机器人学习 Sim2Real 具身智能评测与基准
- [Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](items/Pelican-Sim%202.0%20A%20Unified%20World%20Model%20Simulator%20for%20Open-World%20Embodied%20Interact.md) · 智能体 Agent 世界模型
- [Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](items/Speak%2C%20Plan%2C%20Switch%20A%20Benchmark%20and%20Interactive%20Agent%20Harness%20for%20Acting%20on%20Evol.md) · 多模态基础模型 智能体 Agent 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- [Not Your Average Joe: Role-Guided Robot Acclimation at Deployment](items/Not%20Your%20Average%20Joe%20Role-Guided%20Robot%20Acclimation%20at%20Deployment.md) · 多模态基础模型 具身智能评测与基准

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：3082
- 入选条目：24
- 回填已见条目：0
- 最高分论文：Scaling Reinforcement Learning in World Models for Generalist Embodied Agents
- 最高分论文发布时间：Thu, 24 Dec 2026 00:00:00 -0500
- 主要技术对象分类：具身智能评测与基准 18、多模态基础模型 18、智能体 Agent 16、世界模型 13、视觉语言动作模型 VLA 12、机器人学习 8、Sim2Real 3
- 信息源错误：0
- 自动恢复信息源：1

### 自动恢复信息源

- arXiv Daily - Frontier Embodied AI Robotics Papers: primary failed: HTTP Error 429: Unknown Error (after 1 attempts); recovered via 4/4 configured fallback feeds

</details>
