---
type: research-source
item_id: 4378
title: "FedCGVR: Communication-Efficient Federated Causal Gating and Visual Retrieval for Trustworthy Multi-Agent Learning"
source: "openalex"
published: "2027-01-01"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "doi:10.32604/cmc.2026.089874"
url: "https://doi.org/10.32604/cmc.2026.089874"
generated_by: codex-research-db
aliases:
  - "FedCGVR: Communication-Efficient Federated Causal Gating and Visual Retrieval for Trustworthy Multi-Agent Learning"
topics:
  - "ai-agents"
---

# FedCGVR: Communication-Efficient Federated Causal Gating and Visual Retrieval for Trustworthy Multi-Agent Learning

[원문 열기](https://doi.org/10.32604/cmc.2026.089874)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`A6V2WH2S`)
- 발행일: 2027-01-01
- 저자: Yong Ding, Jiarui Ruan, 紫宁 尹, Jie Chen
- 식별자: `doi:10.32604/cmc.2026.089874`

## 요약·초록

Multi-agent multimodal systems collect valuable but heterogeneous vision–language observations that cannot always be centralized because of ownership, bandwidth, and privacy constraints. Standard federated averaging shares statistical strength, yet it can amplify client-specific shortcuts and unsupported visual predictions under non-independent and identically distributed (non-IID) data. This paper proposes FedCGVR, a communication-efficient framework for federated causal gating and provenance-constrained visual retrieval that freezes the multimodal backbone and collaboratively trains only lightweight reliability adapters. Each agent mines intervention-sensitive visual evidence, constrains local retrieval by provenance, and maintains a private personalization vector. The transmitted adapter update is norm-clipped, sparsified with error feedback, and combined through coordinate-wise trimmed aggregation. We establish finite-probe evidence recovery, an explicit communication ratio, a conditional nonconvex descent bound containing heterogeneity, compression, and aggregation errors, and a finite-horizon unsupported-claim risk bound. A reproducible controlled study executes actual softmax optimization over 12 non-IID agents, five seeds, three test regimes, and 34 communication rounds. Under severe context shift, FedCGVR reaches 56.3% accuracy and a 26.3% unsupported-class prediction rate, compared with 52.7% and 28.5% for the strongest personalized baseline, while reducing cumulative uplink update traffic from approximately 0.18 to 0.08 megabytes (MB). The results characterize a practical reliability–communication trade-off without claiming public-backbone benchmark superiority. Future work will validate the framework with open multimodal backbones and privacy-preserving aggregation under realistic retrieval corpora.

## 내 메모
