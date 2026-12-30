---
type: research-source
item_id: 4317
title: "Trustworthy Task Offloading Under Partial Observability via Task-Conditioned Service-Suitability Feedback"
source: "arxiv"
published: "2026-12-28T01:58:56Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44100"
url: "https://arxiv.org/abs/2612.44100v1"
generated_by: codex-research-db
aliases:
  - "Trustworthy Task Offloading Under Partial Observability via Task-Conditioned Service-Suitability Feedback"
topics:
  - "edge-computing"
---

# Trustworthy Task Offloading Under Partial Observability via Task-Conditioned Service-Suitability Feedback

[원문 열기](https://arxiv.org/abs/2612.44100v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`H3X4BR3I`)
- 발행일: 2026-12-28T01:58:56Z
- 저자: Peng Zhang, Minghui Min, Shiyin Li, Xianbin Wang
- 식별자: `arxiv:2612.44100`

## 요약·초록

In reliability-sensitive yet dynamic mobile edge computing (MEC), terminals must make trustworthy offloading decisions without complete observation of edge-server service conditions and actions of other terminals. Existing trust-aware methods often rely on directly available or task-agnostic trust scores and rarely distinguish a delayed service assessment from the evidential support behind it. We propose task-conditioned service-suitability feedback (TCSF), a pre-decision cloud-toterminal interface that converts the current task profile and frozen eligible service evidence into server-specific suitability scores and support confidence values. TCSF maintains consistent task-conditioned semantics between pre-decision guidance and post-execution evaluation, while confidence reflects task mapping, evidence sufficiency, and freshness. We formulate multiterminal offloading under shared MEC contention as a decentralized partially observable Markov decision process and develop confidence-aware TCSF-prior-guided multi-agent proximal policy optimization (CTP-MAPPO). Its recurrent autoregressive actor performs gate-server-ratio control using TCSF observations and a bounded adjustment of the executable server distribution, while a confidence-qualified auxiliary prior regularizes server selection during training. Multi-seed experiments show that task conditioning increases mean cross-server Spearman correlation by 108.0% over global scoring and counterfactual credit reduces final aggregate cost by 63.7% versus the no-counterfactual ablation. External trust-aware comparisons reveal distinct service-cost operating points rather than universal superiority.

## 내 메모
