---
type: research-source
item_id: 4095
title: "BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory"
source: "arxiv"
published: "2026-12-22T03:38:35Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36217"
url: "https://arxiv.org/abs/2612.36217v1"
generated_by: codex-research-db
aliases:
  - "BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory"
topics:
  - "ai-agents"
---

# BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory

[원문 열기](https://arxiv.org/abs/2612.36217v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZKNRGQWE`)
- 발행일: 2026-12-22T03:38:35Z
- 저자: Jianhong Xin, Jake Schulte, Vinod Durairaj, Gary Chen, Rajeev Ranjan, Terry Ding, Juan Pablo De la Cruz Weinstein
- 식별자: `arxiv:2612.36217`

## 요약·초록

AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGraph, a memory layer that detects such cross-topic conflicts when a fact is written, independent of any query, and settles them under a contract, a rule file that each team writes. For one person the newest statement wins. Across people, both statements stay until a person decides, or a named owner of the topic wins. A language-model agent compares each new fact with facts on linked wiki pages, and deterministic code retires the losing fact and records the decision. On a corporate-finance benchmark with planted cross-topic conflicts, we score detection, resolution, serving, and answering separately, so a correct answer cannot hide an unrepaired memory. In the single-person setting, BeliefGraph detects 30 of 30 planted conflicts on the development set, durably repairs 27 of 30, and serves the corrected value without the outdated one in 26 of 30. On the comparison set it answers 28 of 30 contested questions correctly (93.3%) and recalls 89 of 90 ordinary facts (98.9%). The four compared memory systems either leave both values active or lose ordinary recall. BeliefGraph scores 164 of 199 (82%) on a public long-conversation benchmark. On a second benchmark of 20 two-person conflicts, it answers 20 of 20 questions correctly when a person decides and 19 of 20 when the topic owner decides, and it retires no fact without a recorded decision.

## 내 메모
