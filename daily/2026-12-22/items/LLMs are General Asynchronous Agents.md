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
url: "https://arxiv.org/abs/2609.35427"
published: "Mon, 21 Dec 2026 00:00:00 -0500"
age_days: 0
score: 33
created: 2026-12-22
concepts: ["多模态基础模型", "智能体 Agent", "视觉语言动作模型 VLA"]
---

# LLMs are General Asynchronous Agents

> [!summary] 这篇论文到底做了什么（基于摘要）
> 这篇论文让大语言模型在处理一件事时，也能接收和处理另一件事。它用可以交错运行、共享部分记忆的推理协程，让同一个模型适应视频流、游戏和监控等不同的并发需求。

## 问题

常见智能体按照读取输入、思考、回答或调用工具的顺序循环。现实中的输入却不会等模型思考完毕。监控画面持续变化，游戏仍在推进，用户也可能随时插话。已有方案分别为语音、视频、机器人控制或工具调用设计异步机制，作者想知道，能否用一种通用的推理组织方式处理这些不同的情况。

### 用一个例子理解

理解用例（非论文实验）：监控助手正在总结过去一段时间的仓库活动，新画面出现人员进入限制区域的情况。负责观察的协程更新共享记忆并触发提醒，负责总结的协程继续整理记录，最终输出即时提醒和包含新事件的报告。

## 创新点或方法

作者把推理拆成可以分别推进的协程，由用户或智能体自己定义。不同协程的记忆可以部分重叠，因此一条推理过程能够利用另一条过程获得的信息，同时保留各自需要的上下文。这样就有机会把接收新输入和完成长时间思考分开安排。论文展示的是推理阶段的改造，使用 Qwen 3.x，无需针对展示任务额外训练。协程如何调度、何时同步记忆，摘要未说明。

### 方法如何工作

1. 根据任务中可能同时发生的工作定义多个推理协程，让不同工作获得各自的执行进度。
2. 指定哪些记忆由协程共同访问，使新观察有机会影响正在进行的推理。
3. 推理时交错推进这些协程，让持续输入与较长的处理过程可以共存。摘要只说明到此，具体抢占和同步机制有待核查。
4. 在视频流、游戏和监控任务中使用已有模型，观察这种组织方式能否跨任务工作。

### 必要术语

- 推理协程：可以暂停、恢复并与其他过程交错推进的一段模型推理；用来分别处理并发工作。
- 重叠记忆状态：多个推理过程能够访问部分共同信息；让它们交换任务进展和新观察。
- 异步交互：新输入可以在上一项工作完成前到来并得到处理；这是论文试图支持的交互方式。

## 证据

摘要报告了流式视频理解、电子游戏和监控三类应用，所用模型为 Qwen 3.x，并明确说明无需任务专项训练。提供的材料没有列出对照系统、响应延迟、漏检率、任务准确率或计算开销。这些展示支持同一种思路能够用于多类任务，尚不足以判断它比顺序推理快多少，或是否能稳定满足实时要求。

## 局限

异步运行允许多个过程交错推进，实际硬件是否同时计算是另一个问题。我会特别检查输入速度超过模型处理速度时，系统怎样处理积压，以及慢协程会不会依据过时信息继续行动。

- **判断**：值得读推理调度与记忆共享的实现，至于能否用于严格实时系统，需要看延迟分布和持续负载实验。

## 研究关联

设计持续运行的智能体时，可以先把哪些工作必须及时响应、哪些工作可以慢慢推理分清楚，再决定它们需要共享什么信息。这给已有模型增加并发能力提供了一个值得测试的切入点。

### 下一步读哪里

优先查协程能共享哪些模型状态、谁决定暂停与恢复，以及遇到相互矛盾的更新怎么办。实验部分重点找同等算力下与顺序推理的延迟和准确率对照。

- **概念**：多模态基础模型 智能体 Agent 视觉语言动作模型 VLA
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-22/LLMs are General Asynchronous Agents.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2609.35427v2 Announce Type: replace Abstract: Modern LLMs are increasingly capable as autonomous agents, but they follow sequential interaction cycles: read, think, reply or call tools, repeat. Many real-world use cases are not sequential: voice assistants, embodied agents, and monitoring systems receive new inputs while they think or perform another task. Modern LLMs address this with specialized architectures for voice interaction and video streams, VLAs for robot control, asynchronous tool calling for API usage, and others. In this work, we generalize from different asynchronous tasks to general asynchronous agents that can adapt to different types of concurrency. To achieve this, we develop an asynchronous LLM framework that lets users (or the agents themselves) define inference coroutines with overlapping memory states. We showcase that Qwen 3.x models are capable of asynchronous operation for streaming video understanding, videogames, and monitoring, without task-specific training.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2609.35427
- Authors: George Yakushev, Denis Mazur, Vladimir Bartenev, Vyacheslav Zhdanovskiy, Timofey Byzov, Vladimir Kaurkin, Vadim Pastushenko
- Published: Mon, 21 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
