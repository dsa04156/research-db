---
type: research-source
item_id: 3639
title: "DORI: A Distributed Observation and Reconciliation Interface for Multi-Source Blockchain Event Synchronization in Cloud-Native Systems"
source: "openalex"
published: "2026-12-12"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.3390/fi18120689"
url: "https://doi.org/10.3390/fi18120689"
generated_by: codex-research-db
aliases:
  - "DORI: A Distributed Observation and Reconciliation Interface for Multi-Source Blockchain Event Synchronization in Cloud-Native Systems"
topics:
  - "kubernetes"
---

# DORI: A Distributed Observation and Reconciliation Interface for Multi-Source Blockchain Event Synchronization in Cloud-Native Systems

[원문 열기](https://doi.org/10.3390/fi18120689)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`DW7TZPTX`)
- 발행일: 2026-12-12
- 저자: MD Ariful Islam, Sampad Sikder, Dipanjal Maitra, Md. Antonin Islam, Ashabul Yamin Raad, Md Saef Ullah Miah, Md. Muhidul Islam Khan
- 식별자: `doi:10.3390/fi18120689`

## 요약·초록

Cloud-native services act on blockchain events observed through heterogeneous providers, but observations may be delayed, duplicated, inconsistent, or invalidated by chain reorganizations, compromising dependable downstream processing. We present DORI, a Distributed Observation and Reconciliation Interface: a provider-independent protocol for observing, reconciling, admitting, revising, and tracing blockchain events. DORI specifies a deterministic EventKey for each occurrence, multi-source evidence reconciliation, and admission after contract validation, canonicality verification, and chain-specific finality. It further specifies versioned FINAL and COMP revisions, a durable outbox, and per-revision deduplication. A laboratory prototype using Ethereum Sepolia, Alchemy, The Graph, and RabbitMQ realizes a subset of the specification: event identity, quorum reconciliation, and conflict detection; the outbox, deduplication store, consumer idempotency, and FINAL/COMP revisions are not implemented. In five replays of 1800 transactions, every transaction was confirmed and recorded by both consumers; end-to-end latency (median 516 s) was dominated by batch jobs, and the observability pipeline consumed most container CPU. In 40 paired fault-injection runs (2693 logs), no event was missed; after a WebSocket gap, adding a subgraph source reduced median recovery from 46.1 s to 4.5 s, and with 5% corrupted notifications a two-source quorum admitted none, whereas single-source admission accepted 128.7 per run. Reorganizations were not exercised.

## 내 메모
