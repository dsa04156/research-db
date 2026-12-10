---
type: research-source
item_id: 3328
title: "HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses"
source: "arxiv"
published: "2026-12-09T16:27:07Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15249"
url: "https://arxiv.org/abs/2612.15249v1"
generated_by: codex-research-db
aliases:
  - "HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses"
topics:
  - "self-evolving-harness"
---

# HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.15249v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`U3PFBACI`)
- 발행일: 2026-12-09T16:27:07Z
- 저자: Jiakang Yu, Yun Chen, Jian Yang, Pinyan Lu, Guanhua Chen
- 식별자: `arxiv:2612.15249`

## 요약·초록

Recursive self-improvement allows agents to automate part of harness design by revising the software that governs how they act. Testing candidate edits across tasks requires repeated model calls and environment interactions. A world model could reduce this cost by predicting edit effects before execution. Yet one-step scores can undervalue edits that enable later gains, and a fixed model may lose accuracy as state and edit distributions shift. We introduce HarnessWorld, which models harness edits as state transitions and jointly predicts agent behavior and task performance. During multi-step lookahead, HarnessWorld proposes follow-up edits from predicted successor states and ranks paths by a weighted average of predicted task scores. It evaluates only the first edit of the highest-scoring path on real tasks and updates its World Model online using observed transitions from accepted and rejected edits. Compared with exhaustive evaluation, HarnessWorld achieves higher overall Task Goal Completion on AppWorld and a higher overall Mean Final Score on ScienceWorld. It reduces scored task executions by over 60% on each benchmark and end-to-end GPU hours by 44.2% on AppWorld and 42.9% on ScienceWorld.

## 내 메모
