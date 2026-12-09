---
type: research-source
item_id: 3174
title: "Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure"
source: "arxiv"
published: "2026-12-07T06:45:57Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10445"
url: "https://arxiv.org/abs/2612.10445v1"
generated_by: codex-research-db
aliases:
  - "Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure"
topics:
  - "self-evolving-harness"
  - "cloud-infrastructure"
  - "ai-agents"
---

# Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure

[원문 열기](https://arxiv.org/abs/2612.10445v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]], [[vault/Topics/Cloud infrastructure]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`XJU4E6ID`)
- 발행일: 2026-12-07T06:45:57Z
- 저자: Liang Su, David Chen, Jason Li, Kevin Guo, Teresa Lv
- 식별자: `arxiv:2612.10445`

## 요약·초록

Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI loop. Within each optimization run, the worker searches and measures runtime changes on the open-source FlashRT engine. A stateful Verifier checks evidence, restores experimental context after compaction and controls task exit. Across runs, a cognitive RSI agent diagnoses guidance gaps, writes general Verifier rules and tests revisions in offline paired replay before human approval. On LingBot-VA and NVIDIA Jetson AGX Thor, the worker alone reaches a 3.37x speedup over BF16, adding the Verified Harness reaches 4.86x, and the full system with RSI reaches 10.1x (920.9 ms) with 100% native CUDA Graph execution. In controlled tests from a fixed runtime snapshot, the RSI-evolved Verifier yields an engine 1.97x faster than an early Verifier and 2.27x faster than the same frontier agent without guidance. Other deployments achieve 5.29x over BF16 on FLUX 3 Action (RTX 5090), 6.49x over PyTorch and 2.45x over TensorRT on pi_0.5 (Thor), and 26.07x over OpenPI on pi_0.5 (RTX 5090). Reusing RSI experience on Deformable DETR reduces input tokens by 94.5%; one optimization run costs roughly $110-$125 in API fees. The cognitive RSI agent's adopted revision corrects two previously missed checks while preserving six earlier decisions. Human approval remains before deployment of harness revisions. These results demonstrate RSI across inference optimization and the harness that guides it.

## 내 메모
