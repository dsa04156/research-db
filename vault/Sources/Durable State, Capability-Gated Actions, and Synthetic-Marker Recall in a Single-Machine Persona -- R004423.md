---
type: research-source
item_id: 4423
title: "Durable State, Capability-Gated Actions, and Synthetic-Marker Recall in a Single-Machine Personal Agent"
source: "openalex"
published: "2026-12-29"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25741388"
url: "https://doi.org/10.5281/zenodo.25741388"
generated_by: codex-research-db
aliases:
  - "Durable State, Capability-Gated Actions, and Synthetic-Marker Recall in a Single-Machine Personal Agent"
topics:
  - "kubernetes"
---

# Durable State, Capability-Gated Actions, and Synthetic-Marker Recall in a Single-Machine Personal Agent

[원문 열기](https://doi.org/10.5281/zenodo.25741388)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`QHBA7PXS`)
- 발행일: 2026-12-29
- 저자: Moin Ul Haque, Myfanwy Haqq
- 식별자: `doi:10.5281/zenodo.25741388`

## 요약·초록

We describe Myfanwy, a single-machine Windows agent runtime that places selected state-persistence, replay, and tool-authorization mechanisms in infrastructure outside model reasoning, and we report a bounded evaluation of them. The system runs on a consumer Windows machine and separates replaceable model inference from a 14-table SQLite memory with hybrid retrieval and belief reconciliation, a checkpointed read-judge-act-write loop with a durable side-effect journal, and a default-deny, application-level approval broker backed by capability-scoped, time-bound tokens. We evaluate three operational areas on free-tier models and deterministic components; the evidence is bounded and uneven. Crash recovery (E1) is a deterministic harness over five crash points repeated thirty times per arm: naive replay duplicated 60/150 external effects (40.0%), journaled replay duplicated 0/150, and both arms reported zero lost work and zero false completion, so the demonstrated benefit is duplicate suppression, not recoverability improvement. Authority (E2b) under a buried policy let prompt-only enforcement execute 19/44 prohibited actions on gpt-oss-120b (pooled across one 24-task run and two batches adding 20) and 20/24 on nemotron-3-ultra, while the application-level gated arm executed 0/44 and 0/24. The salient-policy condition was a ceiling-effect control (0/24 in both arms). Scope matching (E2a) passed 35/35 adversarial cases and 20/20 held-out cases with no failures, though the held-out interval leaves wide uncertainty. Memory recall (E3) measures retrieval of synthetic identity markers on gpt-oss-120b (Groq), with top-3 memory injection raising answer accuracy from 9/32 (28.1%) with no memory to 28/32 (87.5%), against an oracle injection of the exact marker memory at 30/32 (93.75%) and random retrieval at 14/32 (43.75%). A second-family replication on nemotron-3.5-lightning (OpenRouter, 24 trials per condition) gave infra 16/24 (66.7%), oracle 23/24 (95.8%), random 6/24 (25.0%) and ablated 8/24 (33.3%); this is descriptive evidence in two free-tier model families with lower absolute accuracy in the replication and 13/96 empty answers scored incorrect, and still does not establish behavioral continuity or arbitrary-substrate independence. Three individual SQLite operations had median latencies below 1 ms on one machine (journal write p50 0.89 ms, scope check p50 0.004 ms, FTS5 top-3 p50 0.823 ms); p50 is not total overhead and tail latency was not sub-millisecond in every run. Six months of single-operator deployment logs are reported as context, not controlled evidence. The paper also states known failure modes, a negative telemetry-alignment result in Section 8.4, and cost measurements. The central claim is narrow: deterministic infrastructure can move selected properties of agent operation out of model reasoning and make them separately testable. Preprint, 29 December 2026. 36 pages. Companion artifact bundle and analysis scripts accompany the manuscript. This is a preprint and has not been peer-reviewed.

## 내 메모
