---
type: research-source
item_id: 4008
title: "O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence"
source: "arxiv"
published: "2026-12-21T08:41:31Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34304"
url: "https://arxiv.org/abs/2612.34304v1"
generated_by: codex-research-db
aliases:
  - "O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence"
topics:
  - "self-evolving-harness"
---

# O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence

[원문 열기](https://arxiv.org/abs/2612.34304v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`7N26SVGG`)
- 발행일: 2026-12-21T08:41:31Z
- 저자: Xiaohang Nie, Zhengxi Yu, Youling Xiang, Zihan Guo, Hanwen Zhu, Yuanjian Zhou, Weinan Zhang
- 식별자: `arxiv:2612.34304`

## 요약·초록

As agents take on longer tasks, limited human attention favors a single persistent interface for conversation, external triggers, and background work. A new message may ask an unrelated question or revise a task already underway. A sequential ReAct loop delays the question, while eager execution can make the revision arrive too late. We introduce O-Machine, an asynchronous harness that lets a single agent run multiple tasks concurrently. It runs speculative trajectories on shared snapshots, coalesces revisions while effects remain revocable, and checks semantic commutativity before commit. Across AppWorld with InterventionBench, Gaia2, and 2,000 simulated worlds spanning 8K to 1M initial tokens, O-Machine cuts quick-request latency by a factor of 11 to 18 and session API cost by 38% to 55% relative to queueing. It reduces cost by 16% to 49% relative to buffered strict optimistic concurrency control. In simulation, the mean commit violation rate is 0.14%, with zero uncommitted action leaks.

## 내 메모
