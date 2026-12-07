---
title: CS2680 Modern AI Systems (Harvard)
short: CS2680 (Harvard)
summary: Harvard 2026 秋研究生课：从 Agent Loop/上下文工程一路拆到 vLLM 式 Serving、KV Cache、投机解码与调度
source: https://cs2680.seas.harvard.edu/
date: 2026-12-07
tags: [course, ai-agent, llm, inference, serving, cuda, optimization, gpu, evaluation, harvard]
---
# CS2680 · Modern AI Systems: Agents and System Optimizations

> **Harvard SEAS，Fall 2026**，主讲 **Juncheng Yang**（Harvard **MaDSys** — Measurement and Design of Systems 研究组支持）。
> 周一/周三 11:15–12:30，SEC LL2.229。官网原文：*"This course follows one agentic system from the agent loop down through the serving stack."*
> 一句话：**跟着一个叫 Mads（Modern Agent Design and Systems）的 agent 系统，从上层的 Claude Code 一路拆到 GPU 上的推理服务。**

## 基本信息（官网口径）

| 项 | 内容 |
|------|------|
| 形式 | 14 周，Part I（LLM 与 Agent 导论）+ Part II（LLM/Agent 的系统） |
| 先修 | **CS61 + 至少一门研究生级系统课**，默认熟练 Python 与 PyTorch |
| 评分 | A1 10% / A2 10% / A3 20% / A4 20% / A5 10% / Project 20% / 参与 10%，**无考试**；加分项上限 10%（报告、课程反馈、提出"当前 AI 解决不了的问题"、A5 榜单） |
| 课件 | 每周 slide PDF 直接公开在课程站（`slides/1_intro.pdf` … `slides/14_agent_serving.pdf`），讲师授权；**官网未提供录像** |
| 旁听 | 官网公告：只要学校政策允许且教室有座位就欢迎旁听，**但旁听不分配算力** |
| 名额 | 已扩到 80 人 |

⚠️ 官网明确写了：课上**不会讲完作业所需的全部知识**，想拿 A 就要做好课后大量自学和实验的准备。

## 课程主线：一个 agent，从上往下拆

`用户提示词 → Agent Loop → 上下文工程 → 请求层 → 调度层 → KV Cache 层 → GPU 层 → 最后一个 token`

核心类比：**Agent = 一台新计算机**——LLM 是 CPU、上下文窗口是 RAM（有限、会满、需要换页）、工具是外设（慢、可并行）、Harness 是操作系统。由此得到两个判断：

1. LLM 系统是**异构**的：prefill 计算受限、decode 访存受限，浮点非确定性让复现变成工程问题，多 GPU 还要算通信。
2. 优化目标不是 tokens/s，而是 **每个成功任务的成本（$/solved task）**——capability × cost × speed 的 Pareto 天际线。

## 14 周日程

| 周 | 主题 | 关键阅读 |
|----|------|----------|
| 1 | 课程总览 | —（A1 发布） |
| 2 | Claude Code 是怎么工作的 | Claude Code 最佳实践、Agentic Engineering Patterns |
| 3 | 100x Engineer with Multi-agents；上下文管理与工具设计 | Anthropic 多 Agent 研究系统、"don't build multi-agents"、ReAct、Lilian Weng 的 Autonomous Agents |
| 4 | 学生分享 A1；多 Agent 架构、协作与通信 | multi-agent research system、scaling agent systems、A2A vs MCP |
| 5 | Agent 记忆与可靠性；Agent 评测 | MemGPT、where agents fail、Agent evaluation and benchmarks |
| 6 | 客座（Snowflake）企业 Agent 开发；成本与性能 | Cost-effective agents（A3 发布） |
| 7 | Agent 安全、自进化 harness | OWASP Agentic Top 10 |
| 8 | LLM 基础（Transformer / Llama 3 / MoE）；GPU 入门 | Transformer、Llama 3、Mixtral、CUDA Programming Guide（A4 发布） |
| 9 | 学生分享：Harness 优化；A3 反馈 | — |
| 10 | GPU 编程续；批处理、分页与并行 | Orca（continuous batching）、vLLM（PagedAttention） |
| 11 | 客座（Meta）：为什么基础设施决定 AI 的节奏；投机解码 | speculative decoding、EAGLE、Medusa、DSpark（A5 发布） |
| 12 | KV Cache 优化与模型架构（学生主讲）；A4 展示 | MQA、GQA、MLA、NSA、Mamba |
| 13 | 期末项目工作（A5 截止） | — |
| 14 | 量化；Agent 系统的路由/调度/前缀缓存/沙箱；期末 poster & demo | FP8、INT vs FP、LLM.int8()、GPTQ、AWQ、KIVI；Preble、LMetric、SMetric、Parrot 等 |

## 五个贯穿式作业

| # | 作业 | 权重 | 内容 |
|---|------|------|------|
| 1 | **Mads-Lens** | 10% | 给 Claude Code 写 Web UI，可视化运行轨迹：工具入参/返回、子 Agent 树、报错定位、每次调用的 token 与花费 |
| 2 | **Mads-Loop** | 10% | 去掉现成客户端，手写 Agent Runtime：结构化工具调用、上下文滑窗、报错重试、退出判定（隐藏测试专测容错） |
| 3 | **Mads-Opt** | 20% | 端到端优化：砍 token、简单任务分流小模型、工具并发、重构上下文；成功率不降的前提下压成本与延迟 |
| 4 | **Mads-Serve** | 20% | 拿掉商业 API，在课程 GPU 上部署开源权重模型，改批处理调度与 KV Cache 复用，按"完成任务数 / 总耗时"打榜 |
| 5 | **Mads-Stack** | 10% | 全栈放开：Agent 架构 + 模型选型 + 推理内核，用 Terminal-Bench 2.0 统一评测 |

## 值得记的概念

- **Agent = Model × Harness**：只改 harness 就能让 SWE-bench 准确率大约翻倍。上下文四种控制手段：**准入、卸载、变换、压缩**；五种失败模式：投毒、干扰、混淆、冲突、漂移。
- **可靠性算术**：单步成功率 95%，50 步任务无错跑完的概率 ≈ 0.95⁵⁰ ≈ **8%** → 必须为失败而设计（重试、预算、止损）。
- **成本公式**：用户数 × 会话数 × 轮数 × 步数 × token 数 × 单价。课程真实数据约 **97.6% 的 token 是缓存读**，主 Agent 单步中位数 200K–300K token。
- **Part II 落点**：Continuous Batching（Orca）→ PagedAttention（vLLM）→ TP/PP/EP/SP → 投机解码（EAGLE/Medusa/DSpark）→ KV 优化（MQA/GQA/MLA）→ 量化（GPTQ/AWQ/KIVI）→ 路由、调度、前缀缓存、沙箱。

## 与库内资源的分工

| 资源 | 关系 |
|------|------|
| [Agent-Learning-Hub (Datawhale)](agent-learning-hub.md) / [深入理解 AI Agent](bojieli-ai-agent-book.md) | 那两份偏 Agent 全景与原理；CS2680 把 Agent 当系统来拆，并强制你亲手实现 runtime 与 serving engine |
| [大模型推理系统入门](llm-inference-system-intro.md) / [zero-to-sglang](zero-to-sglang.md) | 对应 Part II 的 serving 层：前者给地图，后者带你手搓；CS2680 用的是 vLLM 那条线（PagedAttention） |
| [vLLM 中文文档](../1-Official-Docs/vllm-docs-zh.md) | A4 部署开源模型、改批处理与前缀复用时的查阅对象 |
| [Modern GPU Programming For MLSys](mlc-modern-gpu-programming.md) | 补第 8–10 周的 CUDA/GPU 地基 |
| [AIPerf (NVIDIA)](../4-Tools-Frameworks/aiperf.md) | A4/A5 打榜需要严谨测量，AIPerf 是现成的负载端 |

## 注意点

- 课件 PDF 公开，但**没有录像**；社区有 YouTube 逐讲拆解可配合精读。
- 先修门槛高（CS61 + 一门研究生系统课），官网不回外部邮件咨询。
- 旁听虽开放，但 A4/A5 需要课程 HPC，旁听没有算力可用——外部学习者实际能做的是"跟课件 + 自租 GPU 复现作业思路"。
- 课程站：`https://cs2680.seas.harvard.edu/`（备用 `https://cs2680.com`）；榜单 `https://leaderboard.cs2680.com`。

## 个人备注

它的作业链正好把"Agent 工程"和"Infra 系统"焊在一起：前三个作业练 harness/上下文/成本账，后两个直接让你接管 serving engine。对我在做的在侧任务分配与推理方案优化有可迁移的思路——第 14 周的**请求调度、路由、前缀缓存**与"按资源属性分配任务、选最优推理方式"是同一类问题，只是场景从数据中心换成星上。先修要求的 OSTEP / ML Systems 那几本书，库里已有对应资源。

_Last updated: 2026-12-07_
