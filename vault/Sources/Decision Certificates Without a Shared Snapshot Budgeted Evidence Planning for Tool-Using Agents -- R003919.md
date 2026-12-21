---
type: research-source
item_id: 3919
title: "Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents"
source: "arxiv"
published: "2026-12-18T17:13:42Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.31172"
url: "https://arxiv.org/abs/2612.31172v1"
generated_by: codex-research-db
aliases:
  - "Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents"
topics:
  - "ai-agents"
---

# Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents

[원문 열기](https://arxiv.org/abs/2612.31172v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RSHEHN9T`)
- 발행일: 2026-12-18T17:13:42Z
- 저자: K. Bhargavi, Muralidhar Kurni
- 식별자: `arxiv:2612.31172`

## 요약·초록

Tool-using agents often face a decision after reading independent systems at different times. When those systems expose only aggregates, the agent must decide which additional counts to request and when the available evidence cannot justify a verdict. We introduce a certificate for threshold rules over a matched roster and an evidence planner with a fixed observation budget. Two local revision fences bound the observation window at each source. A dynamic program computes the strongest bounds the verifier could obtain by refining selected group counts optimistically. If even those bounds cannot settle the threshold, the agent can abstain without losing a verdict the interval verifier could issue within budget. Across 6,435 procurement and county replay scenarios, adding this stopping rule to a greedy observation policy preserved its verdict on every task. At a budget of four, the rule reduced additional group requests by 26.8% in procurement and 37.9% in the county replay. Every issued verdict agreed with the reference. Controlled PostgreSQL and SQLite fixtures demonstrate independent checks of two decisions using only the source-wide and requested group receipts. We release the planner, replay fixtures, and verifiers.

## 내 메모
