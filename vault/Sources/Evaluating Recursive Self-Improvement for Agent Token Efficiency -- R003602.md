---
type: research-source
item_id: 3602
title: "Evaluating Recursive Self-Improvement for Agent Token Efficiency"
source: "arxiv"
published: "2026-12-14T16:59:41Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22689"
url: "https://arxiv.org/abs/2612.22689v1"
generated_by: codex-research-db
aliases:
  - "Evaluating Recursive Self-Improvement for Agent Token Efficiency"
topics:
  - "self-evolving-harness"
---

# Evaluating Recursive Self-Improvement for Agent Token Efficiency

[원문 열기](https://arxiv.org/abs/2612.22689v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`DASNZXTM`)
- 발행일: 2026-12-14T16:59:41Z
- 저자: Junle Li, Weijian Deng, Hehe Fan
- 식별자: `arxiv:2612.22689`

## 요약·초록

Improving agent token efficiency requires more than shortening responses, as total cost depends on how the agent executes its workflow. Can recursive self-improvement (RSI) reduce this whole-task cost while keeping quality close to baseline? We adapt five representative methods to revise agent harnesses with the model fixed and select low-cost revisions under a quality constraint. Across five representative benchmarks with independent repetitions, three of the 15 method-benchmark pairs with candidates tested in both runs used fewer tokens at equal or higher mean test quality. AFlow cut token use by 79.7% on HotpotQA by sending fewer repeated demonstrations, while RRSI cut it by 22.7% on ALFWorld by shortening checker responses. Call counts changed little in both cases. On HotpotQA, initial AFlow revisions missed the quality threshold in both runs. Subsequent revisions met it and cut token use further. The benefit of inheritance over direct edits at equal cost remains open.

## 내 메모
