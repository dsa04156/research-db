---
type: research-source
item_id: 4340
title: "Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls"
source: "arxiv"
published: "2026-12-29T14:28:28Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46686"
url: "https://arxiv.org/abs/2612.46686v1"
generated_by: codex-research-db
aliases:
  - "Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls"
topics:
  - "self-evolving-harness"
---

# Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls

[원문 열기](https://arxiv.org/abs/2612.46686v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P3A7NM7R`)
- 발행일: 2026-12-29T14:28:28Z
- 저자: Shuyang Xie, Shuxiao Xie, Dezhi Ran, Wei Yang, Tao Xie
- 식별자: `arxiv:2612.46686`

## 요약·초록

Coding agents run tool calls with side effects: deploying services, calling paid APIs, or sending email. When a stop, crash, or timeout interrupts a call, the resumed model initially sees only what the execution harness recorded. Because an interrupted call may finish or keep running unseen, what happened, what the harness knows, and what it reports can diverge. If the harness drops the call or asserts failure without evidence, the model may repeat the action or mislead the user. Judging reports against harness knowledge rather than unobserved outcomes yields one principle: a harness should retain every started call in history and report what it knows, no more and no less. Using HarnessCheck, our automated interruption testbed, we find that 15 coding harnesses (16 versions) violate this principle in 144 of 226 tested scenarios, most often overstating what they know. Code and trace analysis shows that interrupted commands often keep running, yet harnesses discard started calls during recovery or emit generic failure or cancellation errors without checking state. These misleading reports steer real models to repeat actions with side effects or prematurely report missing output. Guided by this principle, a minimal fix preserves call records through recovery and replaces unsupported errors with stop and crash messages that report unknown outcomes and advise checking state. Across five harnesses and five model families, this fix cuts repeats from 203/315 to 11/314.

## 내 메모
