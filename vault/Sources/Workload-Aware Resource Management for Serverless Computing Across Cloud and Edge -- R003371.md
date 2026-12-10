---
type: research-source
item_id: 3371
title: "Workload-Aware Resource Management for Serverless Computing Across Cloud and Edge"
source: "openalex"
published: "2026-12-09"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "doi:10.1145/3801925.3862745"
url: "https://doi.org/10.1145/3801925.3862745"
generated_by: codex-research-db
aliases:
  - "Workload-Aware Resource Management for Serverless Computing Across Cloud and Edge"
topics:
  - "cloud-infrastructure"
---

# Workload-Aware Resource Management for Serverless Computing Across Cloud and Edge

[원문 열기](https://doi.org/10.1145/3801925.3862745)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`FIJECGU8`)
- 발행일: 2026-12-09
- 저자: Manish Pandey
- 식별자: `doi:10.1145/3801925.3862745`

## 요약·초록

Emerging serverless workloads, including agentic AI and machine learning applications, introduce heterogeneous and unpredictable resource demands. Across cloud and edge environments, these demands lead to memory over-provisioning, inefficient function scheduling, idle GPU reservations, and excessive waiting times, resulting in deadline misses. We address these problems with one principle, to make resource decisions at runtime based on the observed workload, and apply it across four stages of a function's life through four complementary techniques. MemPred estimates memory requirements to reduce over-provisioning, while FuncSched prioritizes requests and manages container eviction to reduce cold starts and waiting times. NMIG releases GPU resources through process-level isolation and adaptive device selection, while D3QL uses reinforcement learning to distribute requests across cloud and edge nodes. Experimental evaluations using Apache OpenWhisk, Azure and Alibaba production traces, and ML inference benchmarks show improvements in resource efficiency and execution reliability. FuncMem, combining MemPred and FuncSched, reduces cold starts by 63.5% and average waiting time by 61.7%. NMIG reduces GPU costs by at least 98.5% with no failed requests in the evaluated workloads, while D3QL achieves 99.97% deadline satisfaction across cloud and edge nodes.

## 내 메모
