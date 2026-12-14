---
type: research-source
item_id: 3413
title: "Harness/Model Co-Design at the Architectural Level via Programmable Latent Context"
source: "arxiv"
published: "2026-12-09T19:14:55Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.15697"
url: "https://arxiv.org/abs/2612.15697v1"
generated_by: codex-research-db
aliases:
  - "Harness/Model Co-Design at the Architectural Level via Programmable Latent Context"
topics:
  - "self-evolving-harness"
---

# Harness/Model Co-Design at the Architectural Level via Programmable Latent Context

[원문 열기](https://arxiv.org/abs/2612.15697v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HAT52RS7`)
- 발행일: 2026-12-09T19:14:55Z
- 저자: Amadou Latyr Ngom, Tim Kraska
- 식별자: `arxiv:2612.15697`

## 요약·초록

Agent harnesses communicate with models via text or audiovisual token channels. Current harness/model co-design, largely an extension of post-training, leaves this channel fixed, forcing the harness to flatten all values into native tokens and truncate information at critical points: long trajectories are compacted into summaries, subagents return only their final answers, and retrieval shows only a few candidates. We propose an alternative form of co-design at the architectural level. The harness dynamically programs specialized sub-models that turn arbitrary information into Activation Contexts: latent values written into the model as input-layer embeddings, hidden-layer residuals or directly ingested key-value (KV) pairs. Previously elided or summarized information can then be efficiently made visible to the model without overflowing its context window. We evaluate Activation Contexts on four workloads to show their ability to preserve information with fewer tokens. In all four, the model itself stays frozen; only its inputs are trained. In retrieval question answering, it matches or exceeds text accuracy with 9-19$\times$ fewer tokens. In corpus compression on LongHealth, it matches the 79.5% accuracy of the full text corpus with 10$\times$ fewer tokens, and reaches 81.5% with further training. At the same size, Cartridges reaches 69% despite using ~100$\times$ more training tokens. When resuming compacted agent trajectories, it preserves the information of the full context, even needing fewer continuation tokens on the hardest tasks, while compacting 5.6$\times$ faster than text summarization. In multi-agent synthesis, it lets an agent read its subagents' trajectories, picking a correct run on 86.6% of DeepMath-103K problems where only some subagents are right, versus 76.5-77.2% for text-based synthesis.

## 내 메모
