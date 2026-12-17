---
type: research-source
item_id: 3675
title: "KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU"
source: "openalex"
published: "2026-12-15"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24105"
url: "https://arxiv.org/abs/2612.24105"
generated_by: codex-research-db
aliases:
  - "KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU"
topics:
  - "self-evolving-harness"
---

# KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU

[원문 열기](https://arxiv.org/abs/2612.24105)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`ZIDDV7M9`)
- 발행일: 2026-12-15
- 저자: Yuheng Si, Jiacheng Lu, Lingyi Du, Linye Lyu, Haoji Liu, Yuyue Huang, Weicheng Fang, Liangyu Wang, Kun Zhan, Nanfei Ye, Yu Liu, Cheng Zhuo, Xunzhao Yin, Li Yu
- 식별자: `arxiv:2612.24105`

## 요약·초록

As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators. However, existing benchmarks provide limited insight into how effectively LLMs optimize performance-critical operators across diverse hardware platforms under a common evaluation protocol. We introduce KernelRank, a comprehensive benchmark for evaluating how LLMs optimize kernels through recursive self-improvement (RSI). Hotspot-20 covers 20 kernel optimization tasks from language, image, and video workloads with 114 test cases. We evaluate eight LLMs on an NVIDIA GPU, Zhenwu 810E, and Ascend 950PR, with 80 counted candidate evaluations per search trajectory. For each search with a valid candidate, we independently retest the fastest eligible implementation against device-local PyTorch eager. Our results reveal substantial differences in optimization difficulty across platforms, with models facing the greatest challenges on Ascend. On all three platforms, operators from language models in Hotspot-20 achieve greater average latency savings than those from image and video models. Across devices, the largest gains come early in the search. On Ascend, Model A leads at both 1M and 7M reported tokens per task, while Model N leads after 80 candidate evaluations. Model N also tops the cross-platform leaderboard with 57.83 points out of 100. Model A achieves a comparable overall speedup at about 40% of Model N's estimated API cost. These findings highlight the importance of evaluating both the performance gains and the resources required to achieve them across hardware platforms.

## 내 메모
