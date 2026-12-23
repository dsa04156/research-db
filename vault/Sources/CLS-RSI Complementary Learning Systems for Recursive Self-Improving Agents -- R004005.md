---
type: research-source
item_id: 4005
title: "CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents"
source: "arxiv"
published: "2026-12-21T16:18:36Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.35114"
url: "https://arxiv.org/abs/2612.35114v1"
generated_by: codex-research-db
aliases:
  - "CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents"
topics:
  - "self-evolving-harness"
---

# CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents

[원문 열기](https://arxiv.org/abs/2612.35114v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`T3NQ3EEV`)
- 발행일: 2026-12-21T16:18:36Z
- 저자: Ziyang Zhou, Fangzhou Xie, Ziqi Liu, Moayad Aloqaily, Kun Wang, Yang Liu
- 식별자: `arxiv:2612.35114`

## 요약·초록

Recursive self-improving (RSI) agents learn from their own experience by updating either their model weights or, with the model frozen, the prompts, skills and code of their harness. Most harness-level methods keep an edit whenever it raises the benchmark mean, yet an edit learned from a few failures acts on every later input, so it can break answers the agent already got right and fail to transfer to unseen tasks. We introduce CLS-RSI, which follows complementary learning systems (CLS) theory and separates two update speeds: a fast wake stage admits scoped skills and code only if they fix more than they break on paired probes of recent failures and solved tasks, and a slow sleep stage moves a skill into the always-on core only if held-out tasks lose no more than re-evaluation noise. Judged by the criteria of model editing, the fast stage checks efficacy and locality, measured by negative flips from correct to incorrect, while only the slow stage can test generality. Across nine QA, coding and deep-search benchmarks, CLS-RSI outperforms twelve self-improvement methods, including GEPA, ACE, ADAS and MetaHarness, with the best score on six and an average of 77.11 against 68.35 for the strongest. It passes 83.33% of Terminal-Bench 2.0 tasks against 76.67%, leads on DeepSearchQA by 16 points, and is the only method above its initial harness on every transfer benchmark.

## 내 메모
