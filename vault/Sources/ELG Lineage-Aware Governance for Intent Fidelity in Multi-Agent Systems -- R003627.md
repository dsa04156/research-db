---
type: research-source
item_id: 3627
title: "ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems"
source: "arxiv"
published: "2026-12-14T12:11:21Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22093"
url: "https://arxiv.org/abs/2612.22093v1"
generated_by: codex-research-db
aliases:
  - "ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems"
topics:
  - "ai-agents"
---

# ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.22093v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`U39PDZ5J`)
- 발행일: 2026-12-14T12:11:21Z
- 저자: Chen Song, Jing Li, Tao Xie
- 식별자: `arxiv:2612.22093`

## 요약·초록

A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

## 내 메모
