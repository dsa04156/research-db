---
type: research-source
item_id: 4015
title: "Code2Anything: Agent Harness and World Model Co-Evolution"
source: "arxiv"
published: "2026-12-20T05:40:45Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.32888"
url: "https://arxiv.org/abs/2612.32888v1"
generated_by: codex-research-db
aliases:
  - "Code2Anything: Agent Harness and World Model Co-Evolution"
topics:
  - "self-evolving-harness"
---

# Code2Anything: Agent Harness and World Model Co-Evolution

[원문 열기](https://arxiv.org/abs/2612.32888v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`KH3EHTKJ`)
- 발행일: 2026-12-20T05:40:45Z
- 저자: Ziyang Xu, Wei Wu, Zeyu Zhang, Ling Shao, Hao Tang
- 식별자: `arxiv:2612.32888`

## 요약·초록

When observations diverge from predictions, an agent must determine what to revise in its world model or in the procedures that govern how it observes and acts. In Code2Anything, we examine how executable world models and agent harnesses co-evolve through successive rounds of interaction and revision. Executable code can predict state transitions, construct environments, and generate observations. Agent harnesses use these capabilities to plan actions, execute them, and collect feedback. Retained changes to the world model guide later actions, while retained changes to the harness shape the evidence used to test and revise the model. We compare systems by what they revise, from world models and policies to harnesses and improvement procedures, and by how they retain those changes in external memory, learned parameters, or executable code. Reusing a skill brings a learned solution to a new task, while revising the procedure that produced it changes how the agent learns from later experience. Predicted transitions can be checked against independent observations, constructed environments against behavioral specifications, and retained procedures through their performance on later tasks. Whether changing how the harness collects evidence improves subsequent model revisions and decisions remains open. Comparing joint revision with model-only and harness-only updates on the same tasks under matched budgets would clarify the benefit of updating both. A longer-term question is whether recursive self-improvement can sustain this co-evolution across tasks as agents learn to revise the very procedures they use to propose and test changes to their world models and harnesses.

## 내 메모
