---
type: research-source
item_id: 3370
title: "ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum"
source: "arxiv"
published: "2026-12-08T19:25:51Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.13901"
url: "https://arxiv.org/abs/2612.13901v1"
generated_by: codex-research-db
aliases:
  - "ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum"
topics:
  - "edge-computing"
---

# ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum

[원문 열기](https://arxiv.org/abs/2612.13901v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SIMGUSG5`)
- 발행일: 2026-12-08T19:25:51Z
- 저자: Songyuan Li, Ahmed M. Abdelmoniem
- 식별자: `arxiv:2612.13901`

## 요약·초록

Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses. Edge computing is a solution, yet existing methods (model compression, distributed partitioned LLM inference) often compromise either response quality or efficiency. To this end, we reposition speculative decoding for robust and efficient LLM inference at the collaborative edge-cloud continuum. A lightweight edge-based draft LLM generates candidate tokens, which a powerful cloud-based target LLM batch-verifies to preserve cloud LLM-level output quality. However, naively deploying speculative decoding at edge-cloud falls short in: (1) suboptimal edge draft LLM configurations can waste local computations and slow candidate token generation, impairing end-to-end speculative decoding throughput; (2) it is non-trivial to sustain high-performance speculative decoding in dynamic edge-cloud environments. Therefore, we propose ELIAS (Efficient LLM Inference via Adaptive Speculative Decoding) in collaborative edge-cloud. ELIAS learns the user-query pattern and the speculative decoding behavior on heterogeneous edge devices, based on which edge draft LLM deployment decisions are made by solving a per-edge optimization problem. Furthermore, ELIAS includes a distributed, workload-aware mechanism to tune the edge speculative decoding length at runtime with theoretically-provable close-to-optimal performance guarantees. Experimental results demonstrate that ELIAS improves speculative edge-cloud decoding throughput, reaching 1.48x speedup in different situations over key baselines.

## 내 메모
