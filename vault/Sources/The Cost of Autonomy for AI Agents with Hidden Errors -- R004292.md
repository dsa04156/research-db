---
type: research-source
item_id: 4292
title: "The Cost of Autonomy for AI Agents with Hidden Errors"
source: "arxiv"
published: "2026-12-28T18:06:01Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.45280"
url: "https://arxiv.org/abs/2612.45280v1"
generated_by: codex-research-db
aliases:
  - "The Cost of Autonomy for AI Agents with Hidden Errors"
topics:
  - "ai-agents"
---

# The Cost of Autonomy for AI Agents with Hidden Errors

[원문 열기](https://arxiv.org/abs/2612.45280v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2CHZU23J`)
- 발행일: 2026-12-28T18:06:01Z
- 저자: Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik
- 식별자: `arxiv:2612.45280`

## 요약·초록

AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mistakes stays below a budget at all times. If the agent faces one kind of decision with a steady error rate, and its reviewers are always right, a single test at the start can be enough. If its errors can change unpredictably, we prove that even a perfect track record is not enough. Whatever rule it follows, the agent also needs ongoing random audits and a large enough budget, even if it never makes a mistake. We prove a lower bound on this budget and give a simple rule that achieves it. In experiments on real decisions from two AI models, Jev and Kev9B, a fixed 0.9 confidence threshold never broke a small budget while the tasks stayed easy. When we switched to harder tasks, it broke that budget in over 90% of runs. Our rules kept this below 5% by sending more decisions to a reviewer.

## 내 메모
