---
title: AI Infra 开源项目清单 (小红书 linsq)
short: AI Infra 开源项目清单
summary: 小红书 linsq 整理的 AI Infra 开源项目导航：openmlsys/MLC 入门、FlashInfer、Marlin/DeepGEMM 量化算子与通信重叠
source: https://www.xiaohongshu.com/explore/6b0e6e1a0000000020034cec?xsec_token=CBuTyuPacd5re064o9eiZ_GbuN0TcjzfItA1SWTscPjFg=
date: 2026-12-07
tags: [ai-infra, cuda, kernel, inference, gpu, llm, open-source, roadmap, chinese]
---
# AI Infra 开源项目清单（小红书 linsq）

> 来源：小红书用户 **linsq** 的笔记《推荐一些 ai infra 相关的开源项目》，话题 `#aiinfra #aiinfra学习 #开源项目`。
> ⚠️ 网页版正文被"展开全文"截断，**后半部分仅 APP 可见**；下面只记录能看到的推荐项，并逐条用 GitHub API 核验了仓库是否存在与当前规模（2026-12-07）。原笔记里 `infinigence/` 那条链接不完整，未收录。

## 入门学习项目

| 项目 | 作者评价 / 定位 | Star（2026-12-07） | 备注 |
|------|-----------------|--------------------|------|
| [openmlsys/openmlsys](https://github.com/openmlsys/openmlsys) | 作者当初入门的项目；陈天奇老师他们建立的一组库 | 4,885 | 主语言 TeX，最后 push 2026-10 |
| [mlc-ai/modern-gpu-programming-for-mlsys](https://github.com/mlc-ai/modern-gpu-programming-for-mlsys) | 开源学习项目（实验室还有其他项目） | 1,412 | 即库内已有的 [Modern GPU Programming For MLSys](mlc-modern-gpu-programming.md) |
| [mlc-ai/web-llm](https://github.com/mlc-ai/web-llm) | "很有意思的方向——在浏览器上面调用 LLM" | 19,444 | Apache-2.0，TypeScript，活跃维护 |

## Attention 类

| 项目 | 作者评价 / 定位 | Star（2026-12-07） |
|------|-----------------|--------------------|
| [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer) | "attention 的库不做介绍，水很深很深" | 7,068 |
| Flash Attention From Scratch（文章） | 从 tensor core MMA 讲起，再经 CUTLASS 一步步实现 FlashAttention；作者提醒初学者很吃力，**建议先学 CUDA GEMM、Tensor Core 指令再过渡** | —（原文未给链接） |

## 量化算子类

| 项目 | 精度 / 定位 | Star（2026-12-07） | 备注 |
|------|-------------|--------------------|------|
| [IST-DASLab/marlin](https://github.com/IST-DASLab/marlin) | LLM 领域著名的 **W4A16** 算子，直接基于 MMA 指令，不必先学一大堆 CUTLASS | 1,189 | 最后 push 2024-09，已不活跃 |
| [vllm-project/vllm `csrc/quantization/machete`](https://github.com/vllm-project/vllm/tree/main/csrc/quantization/machete) | **W4A8** 的 Hopper 实现，作者建议配合《W4A16 Mixed GEMM（二）—— Machete》学 CUTLASS | （vLLM 主仓 98,332） | 目录级链接 |
| [deepseek-ai/DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | **block-wise FP8** 算子实现 | 9,263 | MIT，CUDA，活跃 |
| [vllm-project/vllm `csrc/quantization/cutlass_w4a8`](https://github.com/vllm-project/vllm/tree/main/csrc/quantization/cutlass_w4a8) | vLLM 的 W4A8 实现 | （同上） | 目录级链接 |

另有「通信计算重叠类算子」一条，原文只写到 `https://github.com/infinigence/` 就被截断，**具体仓库未确认，暂不收录**。

## 与库内资源的关系

- [Modern GPU Programming For MLSys](mlc-modern-gpu-programming.md) 就是清单里的 MLC 项目，已收录。
- 这条清单偏向 **算子层**（attention / 量化 GEMM），和 [zero-to-sglang](zero-to-sglang.md)（引擎从零实现）、[大模型推理系统入门](llm-inference-system-intro.md)（系统地图）、[AI Infra 大话西游](ai-infra-odyssey.md)（全栈长课）互补：先拿它找具体代码读，再回那几条理解系统位置。
- FlashInfer 也是 [CS2680](cs2680-harvard.md) Part II 与 AIPerf 所涉 serving 栈的 attention 后端之一。

## 注意点

- 这是**二手推荐清单**，不是官方文档；Star 数只是热度快照，会变化，选型请以各仓库 README 与实测为准。
- 网页版内容不完整，若原笔记后半部分（尤其是通信重叠那一节）很关键，需要去小红书 APP 里看全文再补充。
- `marlin` 已近两年未更新，作为原理参考可以，生产选型要另看维护状态。

## 个人备注

这类清单的价值是"知道该去读哪份代码"：量化算子那一组（Marlin / Machete / DeepGEMM）正好把 W4A16、W4A8、FP8 三种精度路线摆在一起，适合做横向对照读。原文那句"attention 的水很深"我认同——先按建议把 CUDA GEMM 和 Tensor Core 补起来，别一上来就啃 FlashAttention。

_Last updated: 2026-12-07_
