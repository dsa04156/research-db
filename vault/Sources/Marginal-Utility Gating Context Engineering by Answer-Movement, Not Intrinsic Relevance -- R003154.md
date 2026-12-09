---
type: research-source
item_id: 3154
title: "Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance"
source: "arxiv"
published: "2026-12-05T21:51:16Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.09200"
url: "https://arxiv.org/abs/2612.09200v1"
generated_by: codex-research-db
aliases:
  - "Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance"
topics:
  - "self-evolving-harness"
---

# Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance

[원문 열기](https://arxiv.org/abs/2612.09200v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`D3W9PT62`)
- 발행일: 2026-12-05T21:51:16Z
- 저자: Prashanth Kumar Murali
- 식별자: `arxiv:2612.09200`

## 요약·초록

Retrieval-augmented generation helps large language models (LLMs) on some questions and hurts them on others, and it is rarely clear in advance which. We propose deciding whether to admit a passage by its marginal utility: whether it moves the answer (influence) and whether the moved answer should be trusted (reliability). We call this Marginal-Utility Gating (MUG) and test it on two opposite medical QA benchmarks: MedQA, where retrieval does not help a strong model, and PubMedQA, where gold context adds 17-21 points. Gates based on the model's verbalized confidence or self-consistency fall short of the best fixed policy on at least one benchmark. Admitting context only when it changes the answer, then filtering it and re-answering, is equivalent to the best fixed policy on both (within +/-0.05), while keeping 1.5-8.4% of the final-answer context for a Claude-family answerer (total input still rises 1.36-1.48x with gpt-4o-mini). Influence is cheap to measure, but whether it helps depends on the evidence. When we vary the poison rate $ρ$ within one dataset, the correlation between movement and benefit falls and crosses zero at $ρ^\star \approx 0.49$, also under length-matched distractors. None of the tested estimators based on the model's own signals, including supervised ones, reliably recovers this sign, so reliability estimation for adversarial evidence remains open.

## 내 메모
