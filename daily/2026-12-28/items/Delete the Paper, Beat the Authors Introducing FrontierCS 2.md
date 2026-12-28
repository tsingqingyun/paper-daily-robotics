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
url: "https://bair.berkeley.edu/blog/2026/12/03/fcs2/"
published: "Thu, 03 Dec 2026 01:00:00 -0800"
age_days: 24
score: 19
created: 2026-12-28
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# Delete the Paper, Beat the Authors: Introducing FrontierCS 2

> [!summary] 这篇论文到底做了什么（基于摘要）
> FrontierCS 2 从论文作者的代码库里删掉核心贡献，让智能体自己补回来，再用原作者的实现检验它能否做得更好。最难的一关是改进必须经得住每个隐藏测试的检查。

## 问题

真实研发经常要求研究者接手已有系统，替换一个组件，反复测量并决定交付哪个版本。竞赛题通常只收一个程序，单元测试主要检查功能，排行榜又容易把不同输入上的得失平均掉。它们很难回答智能体能否在已有研究成果上做出可靠改进。

### 用一个例子理解

理解用例（非论文实验）：删掉数据库里的查询调度器，保留接口和测试环境。智能体根据开发查询反复调整调度策略，最后提交一个版本。隐藏测试发现它整体更快，却让某类长查询超时，因此未通过。

## 创新点或方法

作者保留原仓库的依赖、调用关系和运行环境，将删掉的实现留作私有参照。智能体在隔离环境中修改代码，可以随时提交补丁获取开发集分数和有限的达标信息，最后必须自己选定一个版本。裁判只用这个版本跑隐藏测试，逐项检查相对原实现的门槛。这是评测流程，摘要没有描述额外的模型训练。运行期间的反馈用于帮助智能体修改代码。

### 方法如何工作

1. 从已发表工作的仓库中移除核心实现，保留外围系统，使替代方案能在相同条件下运行。
2. 智能体阅读接口、编写补丁，在开发负载上获取反馈，据此定位性能或质量瓶颈。
3. 限时结束前自行选定最终补丁，把判断哪个方案值得交付也纳入测试。
4. 裁判在隔离环境中运行隐藏负载，逐项核对门槛，再汇总通过率和能力指数。

### 必要术语

- 隐藏工作负载：开发时看不到的输入和运行场景，用来检验优化能否适用于新情况。
- 配套工具（harness）：负责组织模型读代码、执行命令和提交补丁的软件，会影响智能体的实际表现。
- FCI：综合任务难度、指标达标情况和相对参照的得分差距估计能力，帮助区分通过率相近的智能体。

## 证据

据摘要，公开集有 48 项任务，覆盖 13 个计算机领域，每项限时 5 小时。榜单评测了 20 个模型及其配套工具，每项运行一次。Claude Opus 5.5 通过 28 项（58%），两款 Gemini 4 各通过 26 项。能力指数前三名仅差 0.6 分，落在自助抽样区间内。SVG-EAR 视频注意力任务尤其说明问题，GPT-6 Astra 在所有片段上都更快，平均画质也更好，却只通过 48 项检查中的 43 项，因两个片段的画质未达标而失败。

## 局限

作者指出，严格通过率看不出改进究竟有多大，评分遗漏的成本还可能改变结论，例如硬件任务 BBQ 没有计入电路面积。模型与配套工具共同受测，单次运行也难以说明稳定性，榜单差距不能直接归因于模型本身。

- **判断**：值得精读任务构造和失败案例，尤其是平均表现更好却未通过的补丁，它们比榜首排名更能说明研发评测该怎么设计。

## 研究关联

设计智能体评测时，值得把开发反馈、最终选版和隐藏验收分开。尤其对有质量底线的加速任务，应同时报告平均收益和最差输入是否达标，否则很容易把局部退化算成整体进步。

### 下一步读哪里

先核查 SVG-EAR 如何从原实现测量值确定速度和画质容差，再看 BBQ 若加入面积约束会怎样影响判断。读榜单时要区分论文的 12 个智能体评测与摘要更新后的 20 个模型榜单。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：19
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


> 正文获取未成功，本卡仅依据摘要。原始错误：No supported versioned official arXiv HTML URL

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-28/Delete the Paper, Beat the Authors Introducing FrontierCS 2.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

FrontierCS 2 is a benchmark of 48 open-ended research and development tasks in 13 areas of computer science, among them ML systems, HPC, databases, cryptography and robotics. Each task is built from a published paper: we delete the paper’s key contribution from its repository and ask an agent to write it back. The agent passes only if its version is better than the authors’ own code. … The 48 public tasks, grouped by domain: from databases, MLSys and HPC to cryptography, security and robotics. An agent has five hours on each task. While it works, a judge scores its patches on development workloads, and at the end it makes a single submission to a hidden suite. That submission must beat the authors’ code on every metric and every held-out workload. We evaluated 20 models. Claude Opus 5.5 passes the most tasks, 28 of 48 (58%), followed by Gemini 4 Carbon and Gemini 4 Argon with 26 each and Claude Sonnet 5.5 with 24. The lead is narrow: less than one point separates the top three models on our capability index (FCI). The question we actually care about Think about what a second-year PhD student does most weeks. They pick up a published system, inherit its codebase, swap out one component, rerun the paper’s workloads, and check whether they beat the original numbers. A huge share of computer science R&D looks exactly like this. So the question we wanted to answer is not “can an agent solve a puzzle?” but “can an agent do that week of work?” Existing benchmarks don’t quite get there. Open-ended contest benchmarks, including our own FrontierCS 1, hand the agent a problem statement and grade one program after the run ends. Benchmarks that do drop the agent into a real environment tend to grade against unit tests or a leaderboard, stay inside machine learning, or compare against a rubric or a re-implementation instead of the authors’ actual code. FrontierCS 2 closes that gap: the bar is the code the paper’s authors released, measured on the paper’s own workloads, inside the paper’s own repository. FrontierCS 1 FrontierCS 2 Task A problem statement A real repo with the paper’s contribution deleted Agent output One program Patches, submitted any time The bar No known optimum The authors’ code, on held-out workloads Feedback during the run None A development-suite score for every patch Coverage Algorithms + six research areas 13 CS domains Headline metrics Mean score Pass rate, mean score, FCI Building tasks by subtraction Every task starts from a published paper and the code its authors released. We find the code that implements the paper’s contribution, delete it, and leave everything it depends on untouched. The deleted code becomes the human reference: a private oracle that already runs in this repository on these workloads. No re-implementation, no rubric, no guessing what the authors meant. A concrete example: SVG-EAR , an ECCV 2026 sparse-attention method for video diffusion. From the Sparse VideoGen repo we remove the error-aware attention class and three routines (cluster averaging, choosing which cluster pairs to compute exactly, and estimating the rest). The agent gets the repo with those functions still declared and called, and may only edit the files that held them. To pass, its latency must be at most 0.96× the reference’s, with PSNR within 0.25 dB, SSIM within 0.01 and LPIPS within 0.005, on every held-out clip. Pass thresholds come from the reference’s own measurements. The judge scores every submission on a development suite, but the final submission is graded on a hidden suite that adds held-out instances (different seeds, queries or input graphs) the agent never sees. The agent works like a researcher, not a test-taker Inside a run, the agent holds the repository and the judge holds everything that decides the outcome: the evaluator, the hidden suite and the reference. They run in separate sandboxes connected only by a driver, and the agent’s sandbox has no network access beyond it, so it cannot simply download the original code. On GPU tasks the agent can spin up its own development GPUs, while scoring happens on separate verifier hardware. Five hours of wall-clock time per run. Submit a patch whenever you like. Each one returns a development score plus a sanitized message counting how many dev workloads meet each threshold—never the reference’s score or the evaluator’s raw output. Pick your own final answer. At the end the agent names one patch as final, and only that patch is graded on the hidden suite. We don’t rescue it by picking its best dev submission: deciding what to ship is part of research. The judge. The agent reaches only the driver; the evaluator, the held-out suite and the reference stay on the judge side. A higher score is not a pass A run passes only when its final patch beats the human reference on every metric and every held-out workload. That is deliberately strict. We want results the paper’s authors would accept as better, not a speedup bought with a quality regression or a fit to a few workloads. This matters more than we expected. Most runs whose combined final score beats the reference still miss a threshold somewhere. On KV Compaction, for example, Claude Opus 5.5 posts the top score and sits above the human reference, yet falls short of the reference’s accuracy on 2 of 24 articles, so the run fails. A single averaged score would have called that a win. Results: 28 of 48 at the top, and a three-way tie on FCI The leaderboard now covers 20 models, each paired with its own harness (Claude Code, Codex CLI and others) and run once on every task. The headline numbers: Claude Opus 5.5 in Claude Code passes 28 of 48 tasks (58%). Gemini 4 Carbon and Gemini 4 Argon follow at 26, Claude Sonnet 5.5 at 24, and GPT-6 Astra at 22. Below the top eight, no model passes more than 11. A third of the benchmark is out of reach. In the paper’s 12-agent evaluation, 16 of the 48 tasks were not passed by any run. The harness is part of what we measure. We name agents by model, but the same model in a different harness is a different agent. Tasks where each model beats the human reference on every metric and every hidden workload, out of 48. FCI: putting agents and tasks on one scale Pass rate treats an easy task like a hard one and saturates once a model passes everything. So we also fit the FrontierCS Capabilities Index (FCI), an item-response model forked from Epoch AI’s Epoch Capabilities Index. Instead of raw scores, it learns from two things in every run: which of the task’s metrics the run beat, and how far its final score landed from the reference’s. The same fit gives each task a FrontierCS Difficulty Index (FDI): the FCI at which an agent passes it half the time. On FCI, the top of the board is a dead heat: Claude Opus 5.5 at 51.3, Gemini 4 Carbon at 51.0 and Claude Sonnet 5.5 at 50.7, with GPT-6 Astra and Gemini 4 Argon close behind at 48.6 and 48.4. Kimi K2.7 anchors the scale, and ten points equal one logit, so the 0.6-point spread across the top three is well within the bootstrap intervals. The more interesting finding is on the task side: the median task sits at roughly the strongest agent’s FCI. The benchmark spans a wider difficulty range than the agents do, so there is real headroom above today’s best. FrontierCS Capabilities Index (FCI) on the 48 public tasks. What a pass costs Pass rate alone hides a 400× spread in cost. The top cluster (Claude Opus 5.5, both Gemini 4 models, Claude Sonnet 5.5 and GPT-6 Astra) all spend roughly $17–40 per run, with Gemini 4 Carbon the most expensive of the group despite passing two fewer tasks than Opus. The best value is GPT-6.1 Terra and Sol, which pass about 40% of tasks for around $3 a run, roughly a sixth of the frontier’s cost. At the cheap end, DeepSeek V4.1 Flash costs about a dime per run and still passes about one task in eight. Pass rate against mean cost per run (US$, log scale). Costs are estimates; Gemini 4 Carbon is priced at Gemini 4 Argon's rates. The leader depends on your budget In the paper’s cost analysis, capping spending per run changes the ranking. A run still going when the budget runs out counts as having no final submission. At the smallest budgets, DeepSeek V4.1 Flash leads (with the caveat that its costs are lower bounds and depend on token pricing); at the largest, Claude Opus 5.5 does. What the agents actually invented Pass rates tell you how often. Reading the patches tells you what. Three runs stood out, each with its own deep-dive post. Two checksums shrink private lookups by 27%. In QuarterPIR, a private information retrieval scheme, the reference server returns a parity value for every database group, though the client needs only one. Muse Wonder 1.0 replaced them with two checksums, the same construction RAID-6 uses to rebuild two failed disks. Because the client already knows the only two groups where its values can differ, two checksums suffice. Bytes per lookup fell from 1,760 to 1,280, with privacy unchanged. Read the deep dive → QuarterPIR: bytes per lookup at 67 million entries. Hollow points fail the task. Two faster clocks for a hardware priority queue. BBQ is an FPGA priority queue for packet scheduling. Gemini 4 Argon kept the memory layout but resolved the read-after-write check while the read was still in flight. Claude Opus 5.5 moved every counter into registers and updated a whole tree level per cycle—up to 1.84× the reference’s operations per second, versus 1.56× for Argon at the same memory. The catch: Opus’s circuit is among the largest, and the final score doesn’t charge for size. Read the deep dive → BBQ: operations per second as a multiple of the human reference, by tree size. Green: Gemini 4 Argon. Orange: Claude Opus 5.5. The baseline no model could beat. On SVG-EAR, nobody passed. GPT-6 Astra came closest by measuring attention error rather than predicting it, picking the smallest per-head budget under an error bound, and fixing a centroid-estimate bias the paper leaves in. It was faster on every clip and closer to full attention on average—and still failed image quality on two clips, clearing 43 of 48 checks. Speed was never the bottleneck on this task; quality bands were. Read the deep dive → SVG-EAR: mean PSNR against mean time per clip on the twelve hidden clips. No run passes. GPT-6 Astra's 48 checks on SVG-EAR: 43 passed, with misses on two Wan 2.1 clips. What our metrics still miss The case studies are also a confession. The pass/fail bit can’t tell a 27% byte reduction from a marginal one; on QuarterPIR, GPT-6.1 Sol actually scores slightly higher than Muse Wonder with a much smaller saving. The final score on BBQ rewards speed and ignores circuit area. On SVG-EAR, a run that is better on average fails on two clips. We think benchmarks of this kind need to report side costs like these next to the pass, and that FCI with honest intervals is a better summary than any single averaged number. Run it, submit to it, help us extend it Run it yourself. All 48 tasks, evaluators and the judge are public at github.com/FrontierCS/FrontierCS-2 . It installs into your own AWS account; GPU tasks also use Modal, and any OpenAI-compatible model endpoint works. Know the cost. A full 48-task evaluation of Claude Opus 5.5 runs about $1,000 in API fees, $300 in GPU time and $100 in CPU. Get on the leaderboard. Email per-task scores to both qmang@berkeley.edu and wenhao.chai@princeton.edu . Inspect every run. Full trajectories are on Hugging Face and the Kaggle benchmark page. A private set is coming. Beyond the public 48, we hold more than 100 private tasks, to be announced later, that keep the benchmark ahead of contamination. Blog correspondence: lihanc@berkeley.edu Acknowledgments Special thanks to Modal, our lead sponsor, for the compute behind FrontierCS 2, and to Kaggle, the Laude Institute’s Slingshot program, Scale AI, Handshake and Snorkel AI for their support. Thanks to Epoch AI for the ECI and its released code, and to the authors of all 48 source papers whose open code made these tasks possible. Citation @article { mang2026frontiercs2 , title = {FrontierCS 2: A Benchmark for Computer Science R\&D} , author = {Mang, Qiuyang and Chai, Wenhao and He, Runyuan and Li, Dongruixuan and Zheng, Zihan and He, Yujun and Zhou, Xuanyi and Wang, Hao and Ray, Siddhant and Peng, Bo and Ji, Ruyi and Yang, Shuo and Xi, Haocheng and Chen, Boru and Han, Xinyang David and Pan, Melissa and Mishra, Mayank and Yu, Boxi and Liu, Sijia and Akillioglu, Kerem and Pan, Yi and Wang, Zirui and Cemri, Mert and Antunes, Diogo and Wang, Yichuan and Zhang, Aiwei Ivy and Chen, Zhenyang and Zhang, Qizheng and Liu, Kaiyuan and Huang, Wenyuan and Ruan, Sherry and Liu, Shu and Li, Dacheng and Cheng, Zerui and Shen, Zeyu and Zhou, Shang and Chen, Hanfei and Zhang, Yuzhong and Lyu, Bohan and Ao, Qu and Zheng, Han and Jiang, Chonghe and Hu, Jingzhuo and Chen, Xiaokun and Li, Kunjun and Zhong, Zhiqing and Tian, Haoye and Zhao, Tong and He, Yunzhong and Li, Hanchen and Press, Ofir and Jiao, Jiantao and Olukotun, Kunle and Narasimhan, Karthik R. and Shang, Jingbo and Sen, Koushik and Zaharia, Matei and Dimakis, Alex and Stoica, Ion and Gonzalez, Joseph E. and Cheung, Alvin} , journal = {arXiv preprint arXiv:2610.29932} , year = {2026} }

### 来源

- Source: Berkeley BAIR Blog
- URL: https://bair.berkeley.edu/blog/2026/12/03/fcs2/

- Published: Thu, 03 Dec 2026 01:00:00 -0800
- Age days: 24

</details>
