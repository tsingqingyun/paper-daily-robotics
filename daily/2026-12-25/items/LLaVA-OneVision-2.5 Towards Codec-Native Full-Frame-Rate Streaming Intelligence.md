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
url: "https://arxiv.org/abs/2612.38897"
published: "Thu, 24 Dec 2026 00:00:00 -0500"
age_days: 0
score: 36
created: 2026-12-25
concepts: ["多模态基础模型", "智能体 Agent", "具身智能评测与基准"]
---

# LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence

> [!summary] 这篇论文到底做了什么（基于摘要）
> LLaVA-OneVision-2.5（OV2.5）让模型一边回答问题，一边继续观看视频。它借用视频编码时产生的信息，把有限的视觉符号分给各个位置最活跃的画面块，再把持续看视频和生成回答分开执行。

## 问题

高帧率视频有两个独立的瓶颈。首先，大量相邻画面几乎相同，逐帧输入非常昂贵，均匀抽帧又可能漏掉短暂动作。其次，即使视觉输入已经压缩，模型生成长回答时仍可能来不及处理新画面。对需要跟踪屏幕操作或机器人周围变化的系统来说，回答结束时掌握的信息可能已经过时。

### 用一个例子理解

理解用例（非论文实验）：用户让助手解释正在播放的软件操作。讲解过程中，屏幕右下角短暂弹出通知。APC 有机会保留该位置发生变化时的画面块，主流程在回答期间继续接收画面。用户随后追问通知内容时，系统可以利用刚才积累的视觉信息作答。

## 创新点或方法

OV2.5 的 APC 从视频码流中读取各画面块的编码代价，在一段视频内对每个空间位置分别挑选最活跃的块。这样，即使某个角落只在很短的时间内发生变化，也有机会被保留，而且所有空间位置都有覆盖。离线与流式理解共享模型权重，具体训练配方未在摘要中展开。流式推理时，主流程持续接收画面，另开一个解码分支生成回答，完成后再把回答写回主流程的记忆。

### 方法如何工作

1. 读取视频压缩码流已有的块级编码信息，获得各位置随时间变化的线索。
2. 在每个空间位置选出较活跃的画面块，用固定数量的视觉符号覆盖整个画面。
3. 将整理后的视觉信息持续送入主流程，使模型不断更新对视频的理解。
4. 需要回答时分出解码流程，让主流程继续接收新画面，回答完成后再将其写回记忆。

### 必要术语

- 编码代价：视频编码器表示某个画面块所需的代价，本文用它估计哪些局部内容更活跃。
- APC：按空间位置分别从多个时刻选择画面块的方法，用有限预算保留局部变化。
- Fork-and-commit：分出一个流程生成回答，完成后将结果写回持续观看视频的主流程。
- 峰值帧延迟：处理视频时等待最久的画面所经历的延迟，用来检查长回答是否造成严重积压。

## 证据

摘要报告，OV2.5-9B 在 23 个离线视频基准中的 22 个超过均匀抽帧的 Qwen3.5-9B。在其中 10 个基准上，它用少 2.3 至 24.1 倍的视觉符号达到或超过对方最佳成绩。流式 OVO-Bench 得分为 72.0，MOSS-VL-11B 为 70.2。机器人空间指代测试 RefSpatial-Bench 上，两者中的 OV2.5-9B 得到 61.4，比较对象 Qwen3.5-9B 为 40.0。另一个延迟实验中，输入为每秒 1 帧、回答长度为 2,048 个符号时，并行机制将峰值帧延迟从 25.2 秒降至 187 毫秒。

## 局限

摘要称最高支持每秒 30 帧，但 187 毫秒来自每秒 1 帧的实验，不能外推到最高帧率。另一个待核查问题是，不同位置选出的画面块可能来自不同时刻，模型怎样保留事件先后关系？空间指代得分也不能直接代表真机操作成功率。

- **判断**：值得精读 APC 和并行推理两部分，尤其要看它们分别节省了多少视觉预算、消除了多少输入等待。

## 研究关联

做实时视觉系统时，可以把视觉信息筛选和生成期间的输入阻塞分开测量。前者决定模型看到了什么，后者决定它看到得有多晚。即使模型的回答质量相同，这两项差异也可能改变实际可用性。

### 下一步读哪里

先查 APC 的时间窗口、编码代价定义和时间位置表示，再核查解码分支能否获知生成期间的新事件。最后对照不同帧率下的延迟、显存和吞吐量，确认实时运行条件。

- **概念**：多模态基础模型 智能体 Agent 具身智能评测与基准
- **筛选分数**：36
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-25/LLaVA-OneVision-2.5 Towards Codec-Native Full-Frame-Rate Streaming Intelligence.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2612.38897v1 Announce Type: cross Abstract: High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous perception during response generation. To this end, we present LLaVA-OneVision-2.5 (OV2.5), a family of 4B and 9B multimodal models that unify offline and streaming video understanding with shared weights and support full-frame-rate streaming at up to 30 fps through codec-based tokenization. Specifically, Adaptive Peak-Canvas (APC) uses coding costs from the video bitstream to select the most active block at each spatial location across frames, ensuring full spatial coverage within a fixed visual token budget. During streaming inference, fork-and-commit duplex inference architecture allows the parent stream to continuously process incoming frames while a forked decoder generates a response, which is then committed to the parent stream's memory. With codec-based tokenization, OV2.5-9B outperforms Qwen3.5-9B with uniform frame sampling on 22 of 23 offline video benchmarks. On 10 benchmarks, it matches or exceeds Qwen3.5-9B's best score with a 2.3--24.1$\times$ reduction in visual token count. For streaming video understanding, OV2.5-9B achieves an overall score of 72.0 on OVO-Bench, outperforming MOSS-VL-11B (70.2). On RefSpatial-Bench, a spatial referring benchmark for robotics, OV2.5-9B surpasses Qwen3.5-9B by 21.4 points (61.4 vs. 40.0). At an input rate of 1 fps, fork-and-commit reduces peak frame delay during 2,048-token responses from 25.2s to 187ms. We release our code, data, and model weights to facilitate future research.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.38897
- Authors: Yin Xie, Yunyao Yan, Weisong Liu, Feilong Tang, Zijun Li, Kaicheng Yang, Yize Liu, Weiyang Jin, Xinjie Zhang, Xiaoyi Zhang, Xiangru Chen, Yifei Shen, Han Wang, Senqiao Yang, Ming Hu, Xiang An, Manyuan Zhang, Liangchen Liu, Ruqi Huang, Zheyu Yang, Zhangquan Chen, Yuwei Niu, Bin Qin, Zimin Ran, Sihan Xu, Zerui Chen, Xiuwei Zhao, Changrui Chen, Dehua Song, Keming Wu, De Song, Mengdi Xu, Zongyuan Ge, Ziwei Liu, Ziyong Feng, Jiankang Deng
- Published: Thu, 24 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
