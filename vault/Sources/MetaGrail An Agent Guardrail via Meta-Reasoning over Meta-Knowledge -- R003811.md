---
type: research-source
item_id: 3811
title: "MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge"
source: "arxiv"
published: "2026-12-17T13:22:20Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28644"
url: "https://arxiv.org/abs/2612.28644v1"
generated_by: codex-research-db
aliases:
  - "MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge"
topics:
  - "self-evolving-harness"
---

# MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge

[원문 열기](https://arxiv.org/abs/2612.28644v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`372M8B5S`)
- 발행일: 2026-12-17T13:22:20Z
- 저자: Weidi Luo, Tianao Song, Hao Li, Xiaogeng Liu, Zixin Rao, Qiming Zhang, Yutao Wu, Zhaorun Chen, Mengqi Liao, Jooyoung Kim, Le Guan, Ning Zhang, Bo Li, Chaowei Xiao, Zhen Xiang
- 식별자: `arxiv:2612.28644`

## 요약·초록

Large language models (LLMs) have evolved from passive content generators into autonomous agents capable of making tool calls, accessing diverse resources, and acting in real-world environments. Across agent harnesses, this expanded access creates risks such as sensitive data leakage, unauthorized access or actions, and data corruption. Protection requires safety decisions that depend on context, generalize to changing environments, and remain efficient to enforce. Existing approaches do not yet meet all three requirements. We therefore present Meta Agent Guardrail (MetaGrail), a training-free guardrail harness coupling meta-knowledge with meta-reasoning across agent harnesses without manually specified safety policies. MetaGrail automatically generates safety conditions, evidence dependencies, and meta-knowledge, organized in a structured Security Knowledge Base. Its foreground uses meta-reasoning to select conditions for assessment, coordinates auditing subagents, reuses valid evidence, and acquires missing evidence for intervention decisions. Background self-supervision reviews interventions and separately evaluates task completion and execution safety, refining the knowledge base at test time without external safety labels. We evaluate MetaGrail on AgentDojo, AgentDyn, and DecodingTrust-Agent Platform (DTAP) tasks across multiple victim models and agent harnesses. MetaGrail achieves state-of-the-art overall defense among evaluated baselines, with a sample-weighted attack success rate (ASR) of 2.01% and utility of 87.87%. Averaged across two guardrail backbones, auditing a proposed tool call on benign tasks takes 1.67 s with test-time adaptation. The security knowledge base generalizes across domains and execution contexts and remains useful with a different guardrail backbone, even when the victim model changes.

## 내 메모
