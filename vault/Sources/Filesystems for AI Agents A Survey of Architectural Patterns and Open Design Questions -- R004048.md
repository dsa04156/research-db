---
type: research-source
item_id: 4048
title: "Filesystems for AI Agents: A Survey of Architectural Patterns and Open Design Questions"
source: "openalex"
published: "2026-12-18"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.31379"
url: "https://arxiv.org/abs/2612.31379"
generated_by: codex-research-db
aliases:
  - "Filesystems for AI Agents: A Survey of Architectural Patterns and Open Design Questions"
topics:
  - "ai-agents"
---

# Filesystems for AI Agents: A Survey of Architectural Patterns and Open Design Questions

[원문 열기](https://arxiv.org/abs/2612.31379)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`5CA4IFGT`)
- 발행일: 2026-12-18
- 저자: Rohan Puri
- 식별자: `doi:10.48550/arxiv.2612.31379`

## 요약·초록

Agents built on large language models keep their working state in files: plans, notes, intermediate results, and memory that has to outlast a session. In roughly two years this habit has produced a range of storage designs that the storage literature has only begun to record. They include filesystems backed by SQLite and PostgreSQL, stackable kernel filesystems, copy-on-write layers in userspace, namespaces generated on demand from other stores, and managed services that synchronize into a sandbox. We survey seventeen such systems and three research prototypes from a storage-systems point of view. We group them into six families according to what stands between an agent's file operation and stable storage, and compare them on substrate, interface, isolation, consistency, history, and the location of the authoritative copy. Most of the mechanisms are familiar; what has changed is the caller, which is unreliable, runs in short-lived sandboxes in very large numbers, and is itself a model that can be asked to make decisions. We describe six patterns in how the designs respond. Copy-on-write is rebuilt at every layer, control operations move into the namespace, history is kept where a conventional system would roll back (an argument that self-securing storage made in 2000), working copies are local while authority is remote, the writer is denied the right to commit, and reclamation and conflict repair are handed to a model. We then take up eight questions that the designs leave open, on atomicity, crash consistency, provenance, copy-on-write granularity, cache coherence, concurrency, state mobility, and workload characterization. We consider the last the most pressing: the mix of file operations an agent issues has not been published, and several of the other questions wait on it.

## 내 메모
