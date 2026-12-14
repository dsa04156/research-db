---
type: research-source
item_id: 3363
title: "Uvac: Resource-Curve-Driven Predictive Scheduler for Agentic AI Sandboxes"
source: "openalex"
published: "2026-12-08"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.13915"
url: "https://arxiv.org/abs/2612.13915"
generated_by: codex-research-db
aliases:
  - "Uvac: Resource-Curve-Driven Predictive Scheduler for Agentic AI Sandboxes"
topics:
  - "ai-agents"
---

# Uvac: Resource-Curve-Driven Predictive Scheduler for Agentic AI Sandboxes

[원문 열기](https://arxiv.org/abs/2612.13915)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`IIIVMTWF`)
- 발행일: 2026-12-08
- 저자: Nevena Stojković, Audrey Cheng, Christos Kozyrakis
- 식별자: `doi:10.48550/arxiv.2612.13915`

## 요약·초록

AI agents execute multi-step tasks in sandboxes whose memory demands vary over execution. To reduce serving costs, cloud providers need to pack sandboxes densely onto shared machines. Existing schedulers either reserve memory for the worst case, wasting capacity, or pack sandboxes by their current usage, risking out-of-memory (OOM) kills. We show that sandbox memory peaks are short and that memory demand is partly predictable from prior task executions and upcoming tool commands. Based on these insights, we present Uvac, a cluster scheduler that exploits temporal variations in memory demand to densely pack agent sandboxes. Uvac uses predicted memory demand over time to guide placement, then refines memory reservations during execution, reclaims memory between turns, and manages CPU contention to meet latency SLOs. Across five agent workloads, Uvac increases throughput under latency SLOs by 43% over the strongest baseline with no OOM kills and is within 6% of an oracle with perfect memory predictions.

## 내 메모
