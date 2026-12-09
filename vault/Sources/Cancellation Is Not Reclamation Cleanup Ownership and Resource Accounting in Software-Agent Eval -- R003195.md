---
type: research-source
item_id: 3195
title: "Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation"
source: "openalex"
published: "2026-12-03"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.04803"
url: "https://arxiv.org/abs/2612.04803"
generated_by: codex-research-db
aliases:
  - "Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation"
topics:
  - "ai-agents"
---

# Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation

[원문 열기](https://arxiv.org/abs/2612.04803)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`VG8PQMNJ`)
- 발행일: 2026-12-03
- 저자: You Liu, Quanchao Lu
- 식별자: `doi:10.48550/arxiv.2612.04803`

## 요약·초록

Software-agent evaluation depends on execution environments that preserve task state, release resources after interruption, and expose interpretable costs. We compare 15 execution components and eight measurement cases using an operation-level contract record that connects observed events and resource boundaries to engineering decisions. A controlled OpenSandbox Docker study independently reproduces and extends previously reported cancellation retention. In 18 main trials, all 12 normal-destroy and known-ID controls issued SDK deletion and showed container absence at the first post-return check. All six creates cancelled after backend acceptance but before ID delivery retained containers beyond 30 seconds. Finite-lifetime targets were reclaimed by expiry; manual-lifetime targets were removed administratively after observation. A separate default-lifetime check measured expiry reclamation around 600 seconds. The comparison also shows how faster acquisition can accompany greater reserved capacity, and why rollout speedup differs from full-cycle speedup. A six-field checklist connects these findings to evaluation validity, task success, lifecycle events, and resource accounting for software-agent harnesses.

## 내 메모
