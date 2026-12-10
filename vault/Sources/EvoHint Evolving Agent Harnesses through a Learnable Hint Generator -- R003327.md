---
type: research-source
item_id: 3327
title: "EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator"
source: "arxiv"
published: "2026-12-09T17:32:16Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15347"
url: "https://arxiv.org/abs/2612.15347v1"
generated_by: codex-research-db
aliases:
  - "EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator"
topics:
  - "self-evolving-harness"
---

# EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator

[원문 열기](https://arxiv.org/abs/2612.15347v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UVXCQUR9`)
- 발행일: 2026-12-09T17:32:16Z
- 저자: Ziyan Jiang, Yang Li, Zeyu Leo Liu, Ye Liu, Shiyu Chang, Shafiq Joty, Semih Yavuz
- 식별자: `arxiv:2612.15347`

## 요약·초록

Natural-language hints can guide language-model agent training, but their usefulness depends on the agent's current policy and can change as learning progresses. A central challenge is therefore to adapt hints to the evolving agent using feedback from task outcomes. We introduce EvoHint, a framework that jointly trains an agent and a dedicated generator of reflective hints: guidance conditioned on the agent's own attempt and optimized using rewards from subsequent hint-conditioned attempts. The generator draws on a persistent memory of effective hints, adapting retrieved hints to the observed attempt. Fresh same-task agent rollouts provide outcome feedback for generator training and select effective hints for memory updates, allowing guidance to adapt as the agent learns. We evaluate EvoHint under reinforcement learning with and without on-policy self-distillation, alternating agent and generator updates so that the agent learns from generated hints while the generator adapts to the agent's evolving policy. Experiments on two agentic tasks (Search-QA and WebShop) and six mathematical reasoning benchmarks show improvements over the RLSD baseline across model scales, with gains of up to $5.6$ percentage points in agentic task accuracy and up to $3.1$ percentage points in average mathematical reasoning accuracy.

## 내 메모
