---
type: research-source
item_id: 4049
title: "STARE: Lightweight Statistical Tool Selection for SLM-Based Edge Agents"
source: "openalex"
published: "2026-12-21"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.21203/rs.3.rs-11458791/v1"
url: "https://doi.org/10.21203/rs.3.rs-11458791/v1"
generated_by: codex-research-db
aliases:
  - "STARE: Lightweight Statistical Tool Selection for SLM-Based Edge Agents"
topics:
  - "edge-computing"
---

# STARE: Lightweight Statistical Tool Selection for SLM-Based Edge Agents

[원문 열기](https://doi.org/10.21203/rs.3.rs-11458791/v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`UITJXIUN`)
- 발행일: 2026-12-21
- 저자: Ningxin Kong, Navya Goli, James Luo, Boyang Li, Umamaheswara Rao Tida, Ruiyang Qin
- 식별자: `doi:10.21203/rs.3.rs-11458791/v1`

## 요약·초록

AI agents on wearables and home medical devices must analyze sensor data locally to protect privacy. A key step is choosing the right statistical tool for each data stream. Small language models that run on such devices cannot make this choice reliably, and handwritten rules are hard to extend. We present STARE, a lightweight framework that learns tool selection on the device. STARE summarizes each stream with a single-pass statistical profiler and routes it by retrieval over compact tool embeddings. During idle time, it runs every candidate tool on cached data and uses the measured performance gap between tools as the training margin. The embeddings are quantized to 64 bytes each, so a library of ten tools occupies 640 bytes. On 381 real-world sensor streams, STARE achieves 0.817 top-1 accuracy, compared with 0.758 for the best baseline and at most 0.504 for 7–8B language models used as routers. Routing takes about 8.6 ms per stream, 11 to 36 times faster than the language-model routers. Training takes about 5 minutes with under 1 GB of memory on an NVIDIA T4 GPU, and the full pipeline also runs on a single CPU thread.

## 내 메모
