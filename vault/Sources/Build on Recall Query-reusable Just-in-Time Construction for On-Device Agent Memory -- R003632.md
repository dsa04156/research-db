---
type: research-source
item_id: 3632
title: "Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory"
source: "arxiv"
published: "2026-12-14T06:32:06Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.21580"
url: "https://arxiv.org/abs/2612.21580v1"
generated_by: codex-research-db
aliases:
  - "Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory"
topics:
  - "ai-agents"
---

# Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory

[원문 열기](https://arxiv.org/abs/2612.21580v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VCBFV9IG`)
- 발행일: 2026-12-14T06:32:06Z
- 저자: Kuai Yu, Shengwen Liang
- 식별자: `arxiv:2612.21580`

## 요약·초록

Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing substantial time and token overhead. While this design can leverage powerful serving models to maintain high-quality long-term memories, it becomes costly when deployed on-device. On edge devices, token computation directly translates into repeated forward passes on local accelerators such as NPUs, increasing energy consumption and occupying limited system resources. To address these issues, we propose a just-in-time construction framework for agent memory. Instead of eagerly constructing memories when they are written into the memory store, we store raw memory regions with zero LLM cost to preserve the original information. Memory construction is performed on demand only after the query triggers memory regions, and the constructed long-term memory is retained for future reuse. This design exploits the locality and reusability of memory access. In addition, we introduce a prefix-aligned construction-answering pipeline that decouples answering and memory construction, and moves construction out of the end-to-end critical path. By organizing the contexts of the two LLM calls with a shared prefix, the construction task can reuse the KV cache generated during answering, substantially reducing its prefill computation cost and user-visible latency. Experiments across six datasets from three long-term memory benchmarks demonstrate that our approach generalizes across diverse workloads and scales, substantially reducing construction cost and response latency while maintaining strong answer accuracy.

## 내 메모
