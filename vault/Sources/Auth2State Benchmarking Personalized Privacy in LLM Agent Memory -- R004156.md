---
type: research-source
item_id: 4156
title: "Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory"
source: "arxiv"
published: "2026-12-24T07:16:44Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40465"
url: "https://arxiv.org/abs/2612.40465v1"
generated_by: codex-research-db
aliases:
  - "Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory"
topics:
  - "ai-agents"
---

# Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory

[원문 열기](https://arxiv.org/abs/2612.40465v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UNQER46M`)
- 발행일: 2026-12-24T07:16:44Z
- 저자: Haotian Chen
- 식별자: `arxiv:2612.40465`

## 요약·초록

Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. We introduce Auth2State (60 synthetic personas, 491 facts, 72 lifecycle events), which derives for every fact and day the memory state each user's evolving authorization permits, and audits the model's decisions, the memory store and later answers against it. To locate where authorization is lost, we hold the model fixed and vary the write path: explicit decisions, the same decisions replayed through a memory system's API, or the system's default ingestion. Across nine models, three findings emerge. Models follow authorizations they are given but struggle to infer and sustain them, and make divergent default choices without user-specific evidence. Correct decisions do not guarantee compliant states: replay reproduces the explicit decisions almost exactly, yet default ingestion leaves Mem0 stores 37-57 points less privacy-compliant for every model, whatever its adherence, and the gap persists when the simulated-default facts are excluded (27-63 points); privacy instructions and deletion capability narrow it, at a cost in authorized retention. Lifecycle failures cascade: expired memories escape later deletion requests while remaining readable by id. Auth2State extends memory evaluation from what agents can remember to what they are allowed to keep.

## 내 메모
