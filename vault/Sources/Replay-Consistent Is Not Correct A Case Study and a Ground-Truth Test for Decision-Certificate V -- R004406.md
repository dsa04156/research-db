---
type: research-source
item_id: 4406
title: "Replay-Consistent Is Not Correct: A Case Study and a Ground-Truth Test for Decision-Certificate Verifiers"
source: "arxiv"
published: "2026-12-30T15:15:52Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48620"
url: "https://arxiv.org/abs/2612.48620v1"
generated_by: codex-research-db
aliases:
  - "Replay-Consistent Is Not Correct: A Case Study and a Ground-Truth Test for Decision-Certificate Verifiers"
topics:
  - "ai-agents"
---

# Replay-Consistent Is Not Correct: A Case Study and a Ground-Truth Test for Decision-Certificate Verifiers

[원문 열기](https://arxiv.org/abs/2612.48620v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P76FJAPD`)
- 발행일: 2026-12-30T15:15:52Z
- 저자: Shivam Akhauri
- 식별자: `arxiv:2612.48620`

## 요약·초록

A verifier of an AI agent's random tool picks can accept every honest record and still certify a wrong pick. We give a three-part test for such verifiers: compare certified picks with brute force on small cases, check their distribution, and confirm that corrupted records are rejected. Its new part is an exact oracle for verifiers that score only some options. Our earlier certificate passed its replay tests, yet its engine picked the correct winner on only 1.8% of 800 decisions on synthetic trees, about chance. We ran the last two parts on five published verifiers of randomized ML outputs, using small models. Under our reading, none accepted wrong output under a claim it states, but some raise false alarms. A toolkit's detector at its default settings flagged 3.8% of unwatermarked texts, averaged over random keys, which breaks a stated claim if its threshold is read as a z-test. Read without its qualifier, an inference checker's claim fails on a missed edit near the end. A watermark test's p-value formula can return zero, which breaks its stated claim with false alarms, but at its defaults the effect is small. Finally, a worked example, a certificate that passes, costs about as much to check as re-running A* sampling from the committed seed, as its design implies, so it adds an auditable draw, not a saving.

## 내 메모
